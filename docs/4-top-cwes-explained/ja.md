---
x-title: "CWE 上位の表の算出方法"
x-desc: "CVE の行を CWE ID と結合する方法、件数と平均 CVSS によるランキング、「2024年以降」という期間を設けている理由を説明します。"
x-sidebar: "CWE 上位の解説"
x-keywords: "CWE 結合, 平均 CVSS, 2024年以降, MIN_CVE_FOR_SCORE_RANK, CWE トップ100"
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: "CWE 上位の表の算出方法"
      inLanguage: 'ja'
      about: "CWE ランキング"
---

# Top CWE テーブルの算出方法

[`README.md`](../../README.md) にある 2 つの CWE テーブルは、同じ結合結果を 2 通りの方法で順位付けしたものです。このページでは、結合で何をしているのか、2 つの順位付けの軸が何を意味するのか、数値が時間とともに変動する理由を説明します。

## 結合：全 CVE × 参照しているすべての CWE

`data/cve-YYYY.tsv` の各 CVE 行には、1 つ以上の CWE ID を格納する `cwe` 列があります（接頭辞は除去し、`;` で連結）。

```text
CVE-2024-12345  cwe="79;352"     # XSS + CSRF
CVE-2024-67890  cwe="89"          # SQL Injection
CVE-2024-99999  cwe=""            # no weakness category assigned
```

順位付けにあたっては、複数の CWE を持つ行を (CVE, CWE) の組ごとに 1 レコードへ**展開**します。`cwe="79;352"` の CVE は、CWE-79 と CWE-352 の両方に +1 されます。`cwe` が空の CVE は、どこにもカウントされません。

## CVE 件数による順位付け

`report/cwe.top100.by-cve-count.report.tsv` は、展開後の件数の降順ですべての CWE を並べます。同数の場合も順序が安定するよう、平均 CVSS スコアの降順、次に CWE ID の昇順で決めます。

**「since 2024」がある理由：** 期間を絞らないと、全期間の表示は 2008-2018 年の CVE に支配されてしまいます。2010 年ごろの PHP 全盛期の SQL インジェクションが軒並み顔を出し、現代的な脆弱性クラス（LLM プロンプトインジェクション、エージェントの認可、MCP サプライチェーン）はいつまでも上位に入りません。`since 2024` の表示では 2024 年より前をすべて除外するため、順位には**エンジニアがいままさに何を間違えているのか**が反映されます。詳しくは [`.x-cmd/cwe_report.py`](https://github.com/x-cmd/cve/blob/main/.x-cmd/cwe_report.py) の定数 SINCE_YEAR を参照してください。

## 平均 CVSS による順位付け

`report/cwe.top100.by-cve-score.report.tsv` は、関連する CVE の **CVSS 基本スコアの平均値**で CWE を並べます（CWE ごとに 10 件以上のサンプルが必要です。`MIN_CVE_FOR_SCORE_RANK` を参照）。

**中央値ではなく平均値を使う理由：** CVSS スコアは離散的な値（4.0、7.5、9.8 など）に集中するため、中央値ではどの CWE も 7.5 で横並びになってしまいます。平均値であれば、あるクラスが別のクラスより*一貫して*高いスコアになるかどうかが反映されます。

**「サンプル 10 件以上」という下限がある理由：** この下限がないと、`Embedded Malicious Code`（CWE-506）に分類されたスコア 9.8 の CVE-2020-1234 がたった 1 件あるだけで、順位の首位をさらってしまいます。それは単発のインシデントであって、クラス全体の傾向ではありません。10 件という下限によって、こうした外れ値を抑えます。

## 順位に含まれないもの

- **CWE のビューとカテゴリ**（CWE-699「Software Development」、CWE-1000「Research Concepts」）。`cwe_report.py` が順位付けするのは個々の CWE だけで、集約カテゴリはここには表れません。必要な場合は、MITRE のカタログを直接取得してください（[cwe.mitre.org/data/csv/2000.csv.zip](https://cwe.mitre.org/data/csv/2000.csv.zip)）。
- **CWE が空の CVE。** 最近の CVE の約 15-20% は、上流の JSON で `problemTypes[]` が空になっています。年別の統計には含まれますが、どの CWE 順位にも現れません。
- **取り下げ・却下された CVE。** MITRE がレコードを `REJECT` にすると、パイプラインは次回の `tsv.py` 再ビルドでそのレコードを除外します。該当する行はカタログから消えるだけです。

## 実行のたびに数値が変わる理由

テーブルが 4 時間ごとに変化する理由は 2 つあります。

1. **新しい CVE の追加。** 2026 年には、MITRE は 1 日あたり約 50-200 件の CVE を公開しています。それぞれが新しい CWE ID を参照することもあれば、既存の CWE の件数を積み増すこともあります。
2. **CNA による再分類。** CNA は CVE の `problemTypes[]` を更新して公開することがあります。たとえば、当初 CWE-79 しかなかった CVE に CWE-862 を追加する場合です。次回の再ビルドでこれが取り込まれ、行数と順位もそれに応じて変わります。

事前集計した TSV は CI の実行ごとに git へコミットされるため、`git log -- report/cwe.top100.by-cve-count.since-2024.report.tsv` で順位の推移をたどれます。

## ファイルの生成方法

`.x-cmd/cwe_report.py` が結合と順位付けを行い、2 つの TSV（全期間と 2024 年以降）と 2 つの Markdown ファイル（英語版と中国語版）を出力します。中国語版は `data/cwe.zh.tsv` に 1 行以上ある場合にのみ出力されます。このファイルにデータが投入される仕組みは [`1-how-data-is-built.md`](./1-how-data-is-built.md) を参照してください。

## 次に読むドキュメント

- [`1-how-data-is-built.md`](./1-how-data-is-built.md) — パイプラインとスクリプト
- [`2-latest-cves-explained.md`](./2-latest-cves-explained.md) — 各列の意味
- [`4-yearly-stats-explained.md`](./4-yearly-stats-explained.md) — README の 3 つ目のテーブル
- [`5-using-the-data.md`](./5-using-the-data.md) — 順位の TSV を取得して自分で切り分ける
