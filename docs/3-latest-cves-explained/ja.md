---
x-title: "最新 CVE の表の読み方"
x-desc: "README 冒頭の「最新 CVE 10件」の表の読み方です。各列の意味、CVSS の基礎、「patched」が実際に意味することを説明します。"
x-sidebar: "最新 CVE の解説"
x-keywords: "最新 CVE, cve.latest-10.report.md, CVSS 基本値, patched シグナル, NVD リンク"
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: "最新 CVE の表の読み方"
      inLanguage: 'ja'
      about: "cve.latest-10.report.md"
---

# 最新 CVE テーブルの読み方

ページ上部のテーブルは、`.x-cmd/latest.py` が年ごとの TSV の先頭部分から生成するもので、インデックス内の最新 CVE 10 件を表示します。CI の実行のたびに再生成されるため、新たに公開された CVE は、MITRE が登録してから 4 時間以内に掲載されます。

## 列の構成

各行には表示フィールドが 5 つあります。2 つはリンク（`CVE` → NVD の詳細、`CWE` → MITRE の定義）、2 つは判断材料（`Score`、`Description`）、残る 1 つは製品（`Product`）です。

| フィールド | 内容 | 使い方 |
|---|---|---|
| `CVE` | `CVE-2026-90616` のような完全な CVE ID | クリックすると NVD の詳細ページ（影響を受けるバージョン、参考情報、タイムライン）が開きます |
| `Score` | CVSS 基本値の最高値（小数第 1 位まで） | 公表されている深刻度の評価です。9 以上は Critical、7-8.9 は High、4-6.9 は Medium です |
| `Product` | `<vendor>/<product>`（複数ある場合は `;` で連結） | バグがある場所です。あなたの AI スタックも、このいずれかに依存している可能性が高いでしょう |
| `CWE` | 先頭の CWE ID のみ（他にもある場合は `+N` を付加） | バグの*種類*です（XSS、パストラバーサル、eval インジェクションなど） |
| `Description` | 上流の英語説明文の最初の 1 文（80 文字以内） | 「何が起きるか」を示します。続きは CVE のリンク先で確認してください |

## 1 分でわかる CVSS

CVSS（Common Vulnerability Scoring System）は 0–10 の深刻度スコアで、CNA（CVE Numbering Authority。通常はベンダー、または MITRE などの調整機関）が公表します。

**そうです、現役の CVSS には 4 つのバージョンがあります**。いずれも [FIRST.org](https://www.first.org/cvss/)（Forum of Incident Response and Security Teams。CVSS を策定する標準化団体）が保守しています。どのバージョンで公表するかはレコードごとに CNA が選び、エコシステムの他の参加者は CNA が選んだものをそのまま利用するだけです。

- **CVSS v4.0** — 現行の仕様（2023 年以降）。2024 年以降の新しいレコードは、通常 v4 を使います。
- **CVSS v3.1** — 現在の事実上の標準で、2019 年以降、主要な CNA の大半が採用しています。2019〜2024 年のレコードの圧倒的多数がこれです。
- **CVSS v3.0** — v3 系の旧版。v3.1 に置き換えられましたが、一部のレコードには今も残っています。
- **CVSS v2.0** — レガシー版。2017 年より前のレコードの大半に見られます。

**複数のバージョンが併存する理由：** FIRST は CVSS の各バージョンを、独立して保守される安定した標準として扱っています。ツール、スキャナー、過去のレコードはいずれも安定したパースに依存しているため、新版が出ても旧版は廃止されません。CNA は、自らのスコアリングツールやプロセスに合うバージョンを選びます。エコシステム側は、そのすべてに対応する必要があります。

**このリポジトリでは：** `data/cve-YYYY.tsv` には、v4 → v3.1 → v3.0 → v2 の全体で最も高いスコアを 1 つだけ格納しています（優先順位もこの順です）。スコアが空欄なのは CNA が公表していないという意味であり、「深刻度が低い」という意味ではありません。計算の仕組みは [CVSS v4.0 仕様](https://www.first.org/cvss/v4.0/specification-document) を参照してください。手早く調べるなら、[NVD の CVSS 計算ツール](https://nvd.nist.gov/vuln-metrics/cvss/v4-calculator) が最も手軽な対話型ツールです。

## 「パッチあり」は弱いシグナル

元の TSV の 7 列目（`patched`。トップページのテーブルには表示されません）は、MITRE の `containers.cna.solutions[]` が空でなければ `1` になります。注意点は 2 つあります。

- **`solutions[]` のエントリがなくても、未修正とは限りません。** 多くの CNA（特に小規模なオープンソースプロジェクト）は、この構造化フィールドを記入せずに修正を公開しています。メンテナーが `HEAD` で修正済みでも、MITRE には機械可読なシグナルが残りません。
- **`patched: 1` は、インストール済みのバージョンに修正が入っているという意味ではありません。** *上流に修正が存在する*という意味です。固定している依存関係のバージョンにその修正が取り込まれるかどうかは別の問題で、そこは `dependabot` / Renovate / `npm audit fix` の領分です。

## 「最新」の本当の意味

テーブルは `Date` や `Modified` ではなく、**CVE ID** 順に並んでいます。ID の連番部分は数値としてソートされるため、`CVE-2026-90616` は `CVE-2026-90615` より前に来ますが、`CVE-2026-10000` が（登場したとしても）`CVE-2026-99999` より後ろに回されることはありません（通常の 4 桁の範囲を超える番号は、まだ割り当てられていません）。

連番が 5 桁に移行したのは 2025 年半ばです。一時的に `CVE-YYYY-9999` しか表示されなくなった不具合については、[issue #3](https://github.com/x-cmd/cve/issues/3) を参照してください。

## テーブルの生成方法

`report/cve.latest-10.report.{tsv,md}` は `.x-cmd/latest.py` が生成します。このスクリプトは年ごとの TSV の先頭部分だけを読み込み（各年の中はすでに NNNN の降順に並んでいます）、N 件に達するまで行を取り出して、NVD と MITRE CWE へのリンクを含む markdown テーブルを出力します。このファイルの本文は、README の BEGIN/END マーカーで囲まれます。

## 実際のテーブルを見る

現在の上位 10 件は [`README.md`](../../README.md) の冒頭に掲載されており、4 時間ごとに再生成されます。

## 次に読むドキュメント

- [`3-top-cwes-explained.md`](./3-top-cwes-explained.md) — CWE 列が実際に表しているもの
- [`4-yearly-stats-explained.md`](./4-yearly-stats-explained.md) — 「CVE はどれくらいの速さで増えているのか？」テーブル
- [`5-using-the-data.md`](./5-using-the-data.md) — 特定の CVE ID の取得や CWE による絞り込み
