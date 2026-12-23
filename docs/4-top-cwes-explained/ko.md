---
x-title: "상위 CWE 표의 산출 방식"
x-desc: "CVE 행을 CWE id와 조인하는 방법, 건수 및 평균 CVSS로 순위를 매기는 방법, \"2024년 이후\" 기간을 두는 이유를 설명합니다."
x-sidebar: "상위 CWE 설명"
x-keywords: "CWE join, mean CVSS, since 2024, MIN_CVE_FOR_SCORE_RANK, top 100 CWE"
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: "상위 CWE 표의 산출 방식"
      inLanguage: 'ko'
      about: "CWE 순위"
---

# Top CWE 표의 산출 방식

[`README.md`](../../README.md)에 있는 두 CWE 표는 동일한 조인 결과를 두 가지 방식으로 순위를 매긴 것입니다. 이 페이지에서는 조인이 어떤 작업을 하는지, 두 순위 기준이 무엇을 뜻하는지, 그리고 수치가 시간에 따라 왜 달라지는지 설명합니다.

## 조인: 모든 CVE × 각 CVE가 참조하는 모든 CWE

`data/cve-YYYY.tsv`의 각 CVE 행에는 하나 이상의 CWE id를 담는 `cwe` 열이 있습니다(접두사는 제거하고 `;`로 연결).

```text
CVE-2024-12345  cwe="79;352"     # XSS + CSRF
CVE-2024-67890  cwe="89"          # SQL Injection
CVE-2024-99999  cwe=""            # no weakness category assigned
```

순위를 매길 때는 CWE가 여러 개인 행을 (CVE, CWE) 쌍당 레코드 하나로 **explode**합니다. `cwe="79;352"`인 CVE는 CWE-79와 CWE-352에 각각 +1씩 반영됩니다. `cwe`가 비어 있는 CVE는 어디에도 반영되지 않습니다.

## CVE 건수 기준 순위

`report/cwe.top100.by-cve-count.report.tsv`는 모든 CWE를 explode한 건수의 내림차순으로 정렬합니다. 동률일 때도 순서가 고정되도록 평균 CVSS 점수 내림차순, 그다음 CWE id 오름차순으로 정렬합니다.

**"since 2024"가 있는 이유:** 기간을 제한하지 않으면 전체 연도 보기는 2008-2018년의 CVE가 압도합니다. 2010년 PHP 시대의 SQL injection이 빠짐없이 등장하는 반면, 최신 유형(LLM prompt injection, agent authorization, MCP supply chain)은 결코 목록 상단에 오르지 못합니다. `since 2024` 보기는 2024년 이전의 모든 데이터를 제외하므로, 순위에는 **지금 엔지니어들이 무엇을 잘못하고 있는지**가 반영됩니다. [`.x-cmd/cwe_report.py`](https://github.com/x-cmd/cve/blob/main/.x-cmd/cwe_report.py)의 SINCE_YEAR 상수를 참고하십시오.

## 평균 CVSS 기준 순위

`report/cwe.top100.by-cve-score.report.tsv`는 CWE를 연관된 CVE들의 **평균 CVSS base score** 순으로 정렬합니다(CWE당 샘플이 최소 10개 있어야 하며, `MIN_CVE_FOR_SCORE_RANK`를 참고하십시오).

**중앙값이 아닌 평균을 쓰는 이유:** CVSS 점수는 몇몇 이산적인 값(4.0, 7.5, 9.8 등)에 몰려 있어, 중앙값을 쓰면 모든 CWE가 7.5로 동률이 되고 말 것입니다. 평균은 어떤 유형이 다른 유형보다 *체계적으로* 높은 점수를 받는지를 반영합니다.

**"샘플 최소 10개" 하한을 두는 이유:** 이 조건이 없으면 `Embedded Malicious Code`(CWE-506)로 분류된 9.8점짜리 CVE-2020-1234 단 한 건이 순위를 장악해 버립니다. 이는 개별 사건일 뿐 해당 유형의 추세가 아닙니다. 샘플 10개 하한은 이런 이상치를 걸러냅니다.

## 순위에 포함되지 않는 항목

- **CWE 뷰와 카테고리**(CWE-699 "Software Development", CWE-1000 "Research Concepts"). `cwe_report.py`는 개별 CWE만 순위를 매기며, 집계 카테고리는 여기에 표시하지 않습니다. 필요하다면 MITRE 카탈로그를 직접 가져오십시오([cwe.mitre.org/data/csv/2000.csv.zip](https://cwe.mitre.org/data/csv/2000.csv.zip)).
- **CWE가 비어 있는 CVE.** 최근 CVE의 ~15-20%는 업스트림 JSON의 `problemTypes[]`가 비어 있습니다. 이런 CVE는 연도별 통계에는 나타나지만 어떤 CWE 순위에도 나타나지 않습니다.
- **철회/거부된 CVE.** MITRE가 레코드를 `REJECT`로 표시하면 파이프라인은 다음 `tsv.py` 재빌드 때 해당 레코드를 제외하며, 그 행은 카탈로그에서 그대로 사라집니다.

## 실행할 때마다 수치가 달라지는 이유

표가 4시간마다 바뀌는 이유는 두 가지입니다.

1. **새로운 CVE의 유입.** MITRE는 2026년에 하루 ~50-200건의 CVE를 공개하며, 각 CVE는 새로운 CWE id를 참조하거나 기존 CWE의 건수를 늘릴 수 있습니다.
2. **CNA의 재분류.** CNA는 CVE의 `problemTypes[]`를 업데이트해 게시할 수 있습니다. 예를 들어 원래 CWE-79만 있던 CVE에 CWE-862를 추가하는 식입니다. 재빌드는 다음 실행 때 이를 반영하며, 그에 따라 행 수와 순위가 바뀝니다.

사전 집계된 TSV는 CI를 실행할 때마다 git에 커밋되므로, `git log -- report/cwe.top100.by-cve-count.since-2024.report.tsv`로 순위가 그동안 어떻게 변해 왔는지 확인할 수 있습니다.

## 파일이 빌드되는 방식

`.x-cmd/cwe_report.py`는 조인과 순위 산정을 수행하고, TSV 두 개(전체 연도 + 2024년 이후)와 markdown 파일 두 개(영어 + 중국어)를 생성합니다. 중국어 버전은 `data/cwe.zh.tsv`에 행이 하나 이상 있을 때만 생성됩니다. 해당 파일이 어떻게 채워지는지는 [`1-how-data-is-built.md`](./1-how-data-is-built.md)를 참고하십시오.

## 다음에 읽을 문서

- [`1-how-data-is-built.md`](./1-how-data-is-built.md) — 파이프라인 + 스크립트
- [`2-latest-cves-explained.md`](./2-latest-cves-explained.md) — 열의 의미
- [`4-yearly-stats-explained.md`](./4-yearly-stats-explained.md) — README의 세 번째 표
- [`5-using-the-data.md`](./5-using-the-data.md) — 순위 TSV를 가져와 직접 분석하기
