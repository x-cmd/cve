---
x-title: "データの構築方法"
x-desc: "CVEProject/cvelistV5が、このリポジトリの年別TSVに4時間ごとに変換される仕組みです。"
x-sidebar: "データの構築方法"
x-keywords: "cvelistV5, tsv.py, cwe.py, cwe_zh.py, release.yml, CIパイプライン, xz"
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: "データの構築方法"
      inLanguage: 'ja'
      about: "x-cmd/cveパイプライン"
---

# データの生成方法

4 時間ごとに、GitHub Actions の CI が [CVEProject/cvelistV5](https://github.com/CVEProject/cvelistV5) をクローンし、すべての CVE JSON レコードを走査して、年ごとに分割した 9 列の TSV を出力します。MITRE の CWE カタログも同じ方法で取得します。パイプライン全体は 6 本の Python スクリプトと 1 つのワークフローファイルだけで構成され、いずれも依存関係はありません。

## パイプラインの概要

```text
cvelistV5 JSON ─► tsv.py ─► data/cve-YYYY.tsv
                                  │
mitre.org 2000.csv ─► cwe.py ─► data/cwe.tsv + data/cwe.slim.tsv
                                  │
cwe.org.cn pages   ─► cwe_zh.py ─► data/cwe.zh.tsv
                                  │
                                  ├─► cwe_report.py ─► report/cwe.report.{tsv,md,zh.md}
                                  ├─► latest.py     ─► report/cve.latest-N.report.{tsv,md}
                                  └─► report.py     ─► report/cve.report.{tsv,md}

release.yml inline step ─► README.md + README.cn.md (front-of-page tables)
release.yml xz step      ─► release/data/*.xz (xz-compressed TSVs)
```

## スクリプト(すべて Python 3.8+ の標準ライブラリのみ)

| スクリプト | 読み込み | 書き出し | 処理内容 |
|---|---|---|---|
| `.x-cmd/tsv.py` | cvelistV5 JSON | `data/cve-YYYY.tsv` | CVE ごとに 1 行、9 列、NNNN の数値降順でソート |
| `.x-cmd/cwe.py` | MITRE 2000.csv | `data/cwe.tsv` + `data/cwe.slim.tsv` | 全 21 列のカタログ + id→name の 2 列版 |
| `.x-cmd/cwe_zh.py` | cwe.org.cn の ID 別 HTML | `data/cwe.zh.tsv` | MITRE 公式の中国語ミラー、カバー率は約 91% |
| `.x-cmd/cwe_report.py` | `data/cve-*.tsv` + `data/cwe.{slim,zh}.tsv` | `report/cwe.report.{tsv,md,zh.md}` | 件数順 / スコア順の Top-N CWE |
| `.x-cmd/latest.py` | `data/cve-*.tsv` (先頭のみ) | `report/cve.latest-N.report.{tsv,md}` | フロントページの表に載せる最新 N 件の CVE |
| `.x-cmd/report.py` | `data/cve-*.tsv` | `report/cve.report.{tsv,md}` | 年ごとの CVE 件数 + CVSS の平均 / 最大 |

`_cve_index.py` は、上記のすべてが使う共通のパーサー(json → 9 セルの行)と IO ヘルパーです。

## スケジュール

`.github/workflows/release.yml` は 4 時間ごと(`37 */4 * * *` UTC)に加え、`main` への push のたびに実行されます。典型的な実行の流れは次のとおりです。

1. [CVEProject/cvelistV5](https://github.com/CVEProject/cvelistV5) を shallow で**クローン**します。
2. **tsv.py --rebuild** — すべての CVE JSON を走査し、`data/cve-YYYY.tsv` を書き出します。
3. **cwe.py** — MITRE の CWE カタログを取得 → `data/cwe.{tsv,slim.tsv}`。
4. **cwe_zh.py** — cwe.org.cn から中国語名を取得 → `data/cwe.zh.tsv`。
5. **cwe_report.py** — Top-N CWE ランキング → `report/cwe.report.*`。
6. **latest.py** — 最新の CVE 10 件 → `report/cve.latest-10.report.*`。
7. **report.py** — 年ごとの統計 → `report/cve.report.*`。
8. **インライン結合** — Markdown レポートを `README.md` と `README.cn.md` に差し込みます(BEGIN/END マーカー方式、冪等)。
9. 新しい `data/`、`report/`、README ファイルを `main` に**コミット**し直します。
10. 変更のあった年次 TSV をそれぞれ **xz -9** で圧縮し、`cve-all.tar.xz` を再パックします。
11. GitHub の [`data`](https://github.com/x-cmd/cve/releases/tag/data) リリースに**アップロード**します。対象は変更されたアセットのみです(前回のリリースの tarball と `cmp` でバイト単位比較)。

変化のない日(アップストリームの更新がゼロ)はステップ 9〜11 が丸ごとスキップされ、利用側でキャッシュした sha256 は有効なままです。

## 何がどこに置かれるか

- **`data/cve-*.tsv`** は git に**含まれません**。CI の実行のたびに再生成され、`cve-YYYY.tsv.xz` というリリースアセットとしてのみ配布されます。
- **`report/*.{tsv,md}`** は git に含まれます。事前集計されたランキングとフロントページ用の Markdown が、README の表の信頼できる唯一の情報源です。
- **`data/cwe.{tsv,slim.tsv,zh.tsv}`** は git に含まれます。変更はまれ(多くても四半期に 1 回)なので、コミットしてもコストはわずかです。

## 9 つの列(TL;DR — 完全なリファレンスは後述)

`cve`、`year`、`no`、`vp`、`ghsa`、`score`、`patched`、`cwe`、`desc`。各フィールドの意味は [`2-latest-cves-explained.md`](./2-latest-cves-explained.md) を参照してください。

## 次に読むもの

- [`3-top-cwes-explained.md`](./3-top-cwes-explained.md) — Top 10 CWE の表の算出方法
- [`4-yearly-stats-explained.md`](./4-yearly-stats-explained.md) — YTD、スコアありとなし、合計
- [`5-using-the-data.md`](./5-using-the-data.md) — curl / `x cve` / Python の具体的なレシピ
