---
x-title: "데이터 생성 방식"
x-desc: "CVEProject/cvelistV5가 4시간마다 이 저장소의 연도별 TSV로 변환되는 과정입니다."
x-sidebar: "데이터 생성 방식"
x-keywords: "cvelistV5, tsv.py, cwe.py, cwe_zh.py, release.yml, CI 파이프라인, xz"
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: "데이터 생성 방식"
      inLanguage: 'ko'
      about: "x-cmd/cve 파이프라인"
---

# 데이터 구축 방식

4시간마다 GitHub Actions의 CI 실행이 [CVEProject/cvelistV5](https://github.com/CVEProject/cvelistV5)를 클론하여 모든 CVE JSON 레코드를 순회하고, 연도별로 색인한 9열 TSV를 생성합니다. MITRE CWE 카탈로그도 같은 방식으로 가져옵니다. 전체 파이프라인은 Python 스크립트 6개와 워크플로 파일 1개로 이루어져 있으며, 모두 외부 의존성이 없습니다.

## 파이프라인 개요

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

## 스크립트(모두 Python 3.8+ 표준 라이브러리)

| 스크립트 | 입력 | 출력 | 역할 |
|---|---|---|---|
| `.x-cmd/tsv.py` | cvelistV5 JSON | `data/cve-YYYY.tsv` | CVE당 1행, 9열, NNNN 기준 숫자 내림차순 정렬 |
| `.x-cmd/cwe.py` | MITRE 2000.csv | `data/cwe.tsv` + `data/cwe.slim.tsv` | 21열 전체 카탈로그 + 2열 id→name |
| `.x-cmd/cwe_zh.py` | cwe.org.cn의 id별 HTML | `data/cwe.zh.tsv` | MITRE 공식 중국어 미러, 커버리지 약 91% |
| `.x-cmd/cwe_report.py` | `data/cve-*.tsv` + `data/cwe.{slim,zh}.tsv` | `report/cwe.report.{tsv,md,zh.md}` | 건수/점수 기준 Top-N CWE |
| `.x-cmd/latest.py` | `data/cve-*.tsv`(앞부분만) | `report/cve.latest-N.report.{tsv,md}` | 첫 페이지 표에 넣을 최신 CVE N건 |
| `.x-cmd/report.py` | `data/cve-*.tsv` | `report/cve.report.{tsv,md}` | 연도별 CVE 건수 + 평균/최대 CVSS |

`_cve_index.py`는 위의 모든 스크립트가 함께 사용하는 공용 파서(json → 9칸 행) 겸 IO 헬퍼입니다.

## 실행 일정

`.github/workflows/release.yml`은 4시간마다 `37 */4 * * *` UTC에 실행되며, `main`에 push할 때마다도 실행됩니다. 일반적인 실행 흐름은 다음과 같습니다.

1. [CVEProject/cvelistV5](https://github.com/CVEProject/cvelistV5)를 shallow **클론**합니다.
2. **tsv.py --rebuild** — 모든 CVE JSON을 순회하여 `data/cve-YYYY.tsv`를 작성합니다.
3. **cwe.py** — MITRE CWE 카탈로그를 가져와 → `data/cwe.{tsv,slim.tsv}`에 저장합니다.
4. **cwe_zh.py** — cwe.org.cn에서 중국어 명칭을 가져와 → `data/cwe.zh.tsv`에 저장합니다.
5. **cwe_report.py** — Top-N CWE 순위 → `report/cwe.report.*`.
6. **latest.py** — 최신 CVE 10건 → `report/cve.latest-10.report.*`.
7. **report.py** — 연도별 통계 → `report/cve.report.*`.
8. **인라인 병합** — 마크다운 보고서를 `README.md`와 `README.cn.md`에 끼워 넣습니다(BEGIN/END 마커 사용, 멱등).
9. 새로 생성된 `data/`, `report/`, README 파일을 `main`에 다시 **커밋**합니다.
10. 변경된 연도별 TSV를 각각 **xz -9**로 압축하고 `cve-all.tar.xz`를 다시 패키징합니다.
11. [`data`](https://github.com/x-cmd/cve/releases/tag/data) GitHub release에 **업로드**합니다. 변경된 asset만 올립니다(이전 release의 tarball과 바이트 단위 `cmp` 비교).

아무 변경도 없는 날(upstream 변동 0건)에는 9-11단계를 통째로 건너뛰므로, 사용자가 캐시해 둔 sha256은 계속 유효합니다.

## 산출물의 저장 위치

- **`data/cve-*.tsv`**는 git에 **없습니다**. CI를 실행할 때마다 다시 만들어지며 `cve-YYYY.tsv.xz` release asset으로만 배포됩니다.
- **`report/*.{tsv,md}`**는 git에 있습니다. 미리 집계한 순위와 첫 페이지용 마크다운이 README 표의 원천 데이터(source of truth)입니다.
- **`data/cwe.{tsv,slim.tsv,zh.tsv}`**는 git에 있습니다. 거의 바뀌지 않으므로(많아야 분기에 한 번) 커밋해도 부담이 적습니다.

## 9개 열(요약 — 전체 레퍼런스는 뒤에서)

`cve`, `year`, `no`, `vp`, `ghsa`, `score`, `patched`, `cwe`, `desc`. 필드별 의미는 [`2-latest-cves-explained.md`](./2-latest-cves-explained.md)를 참고하십시오.

## 다음에 읽을 문서

- [`3-top-cwes-explained.md`](./3-top-cwes-explained.md) — Top 10 CWE 표의 산출 방식
- [`4-yearly-stats-explained.md`](./4-yearly-stats-explained.md) — YTD, 점수 있음/없음, 합계
- [`5-using-the-data.md`](./5-using-the-data.md) — 바로 쓸 수 있는 curl / `x cve` / Python 레시피
