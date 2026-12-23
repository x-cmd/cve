---
x-title: "최신 CVE 표 읽기"
x-desc: "README 상단의 \"최신 CVE 10건\" 표를 읽는 방법입니다. 각 열의 의미, CVSS 입문, \"patched\"의 실제 의미를 설명합니다."
x-sidebar: "최신 CVE 설명"
x-keywords: "latest CVEs, cve.latest-10.report.md, CVSS base score, patched signal, NVD link"
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: "최신 CVE 표 읽기"
      inLanguage: 'ko'
      about: "cve.latest-10.report.md"
---

# 최신 CVE 표 읽는 법

페이지 상단의 표는 `.x-cmd/latest.py`가 연도별 TSV의 앞부분을 읽어 생성하며, 인덱스에서 가장 최신인 CVE 10개를 보여 줍니다. CI가 실행될 때마다 다시 생성되므로, 새로 공개된 CVE는 MITRE가 기록한 지 4시간 안에 나타납니다.

## 열 구성

각 행에는 눈에 보이는 필드가 5개 있습니다. 이 중 두 개는 포인터(`CVE` → NVD 상세 정보, `CWE` → MITRE 정의), 두 개는 신호(`Score`, `Description`), 나머지 하나는 제품(`Product`)입니다.

| 필드 | 내용 | 활용법 |
|---|---|---|
| `CVE` | `CVE-2026-90616` 형식의 전체 CVE ID | 클릭하면 NVD 상세 페이지(영향받는 버전, 참고 자료, 타임라인)로 이동합니다 |
| `Score` | 가장 높은 CVSS 기본 점수, 소수점 한 자리 | 공개된 심각도 등급입니다. 9+는 심각, 7-8.9는 높음, 4-6.9는 중간입니다 |
| `Product` | `<vendor>/<product>`, 여러 개면 `;`로 연결 | 버그가 있는 곳입니다. 여러분의 AI 스택은 이 중 하나에 의존하고 있을 가능성이 큽니다 |
| `CWE` | 첫 번째 CWE ID만 표시(더 있으면 `+N`) | 버그의 *유형*입니다(XSS, path traversal, eval injection, ...) |
| `Description` | 업스트림 영문 설명의 첫 문장, 80자 이하 | "무슨 문제인지"를 알려 줍니다. 나머지는 CVE 링크에서 확인하십시오 |

## 1분 만에 이해하는 CVSS

CVSS(Common Vulnerability Scoring System)는 CNA(CVE Numbering Authority, 보통 벤더나 MITRE 같은 조정 기관)가 공개하는 0–10 범위의 심각도 점수입니다.

**그렇습니다. 현재 사용 중인 CVSS 버전은 네 가지이며**, 모두 [FIRST.org](https://www.first.org/cvss/)(Forum of Incident Response and Security Teams, CVSS를 관장하는 표준화 기구)가 관리합니다. CNA가 레코드마다 어떤 버전을 공개할지 정하고, 생태계의 나머지는 CNA가 고른 것을 그대로 가져다 쓸 뿐입니다.

- **CVSS v4.0** — 현행 사양(2023+). 2024+년의 신규 레코드는 대개 v4를 사용합니다.
- **CVSS v3.1** — 현재의 사실상 표준으로, 2019년부터 대부분의 주요 CNA가 사용합니다. 2019–2024년 레코드의 절대다수가 이 버전입니다.
- **CVSS v3.0** — 이전의 v3 변형입니다. v3.1로 대체되었지만 일부 레코드에는 아직 남아 있습니다.
- **CVSS v2.0** — 레거시 버전으로, 2017년 이전 레코드 대부분에 있습니다.

**여러 버전이 공존하는 이유:** FIRST는 각 CVSS 버전을 독립적으로 유지 관리되는 안정 표준으로 취급합니다. 도구, 스캐너, 과거 레코드가 모두 안정적인 파싱에 의존하기 때문에, 새 버전이 나와도 이전 버전을 폐기하지 않습니다. CNA는 자신의 채점 도구와 프로세스에 맞는 버전을 고릅니다. 생태계는 이 모두를 처리해야 합니다.

**이 저장소에서는:** `data/cve-YYYY.tsv`에 v4 → v3.1 → v3.0 → v2 전체(이 순서가 우선순위)에서 가장 높은 점수 하나를 저장합니다. 점수가 비어 있으면 CNA가 점수를 공개한 적이 없다는 뜻이지, "심각도가 낮다"는 뜻이 아닙니다. 계산 원리는 [CVSS v4.0 사양](https://www.first.org/cvss/v4.0/specification-document)을 참고하십시오. 빠르게 확인할 때는 [NVD의 CVSS 계산기](https://nvd.nist.gov/vuln-metrics/cvss/v4-calculator)가 가장 사용하기 쉬운 대화형 도구입니다.

## "패치 있음"은 약한 신호입니다

원본 TSV의 7번째 열(`patched`, 첫 페이지 표에는 표시되지 않음)은 MITRE의 `containers.cna.solutions[]`가 비어 있지 않으면 `1`입니다. 주의할 점이 두 가지 있습니다.

- **`solutions[]` 항목이 없다고 해서 패치되지 않았다는 뜻은 아닙니다.** 많은 CNA(특히 소규모 오픈소스 프로젝트)가 이 구조화 필드를 채우지 않은 채 수정본을 배포합니다. 메인테이너가 `HEAD`에서 이미 고쳤어도 MITRE에는 기계가 읽을 수 있는 신호가 없습니다.
- **`patched: 1`이라고 해서 설치된 버전에 수정 사항이 들어 있다는 뜻은 아닙니다.** *업스트림에 수정본이 존재한다*는 뜻입니다. 고정해 둔 의존성 버전에 그 수정이 반영되는지는 별개의 문제이며, 이는 `dependabot` / Renovate / `npm audit fix`의 영역입니다.

## "최신"의 정확한 의미

표는 `Date`나 `Modified`가 아니라 **CVE ID**를 기준으로 정렬됩니다. ID의 일련번호 부분을 숫자로 정렬하므로 `CVE-2026-90616`이 `CVE-2026-90615`보다 앞에 옵니다. 하지만 `CVE-2026-10000`은 (나타나더라도) `CVE-2026-99999` 뒤로 밀려나지 않습니다(자연스러운 4자리 범위 위로는 아직 할당되지 않았습니다).

일련번호가 5자리로 넘어간 것은 2025년 중반입니다. 잠시 `CVE-YYYY-9999`만 표시되었던 버그는 [issue #3](https://github.com/x-cmd/cve/issues/3)을 참고하십시오.

## 표가 만들어지는 과정

`report/cve.latest-10.report.{tsv,md}`는 `.x-cmd/latest.py`가 생성합니다. 이 스크립트는 연도별 TSV의 앞부분(연도 안에서 이미 NNNN 내림차순으로 정렬됨)만 읽어 N개가 될 때까지 행을 가져온 다음, NVD와 MITRE CWE 링크가 포함된 markdown 표를 출력합니다. README의 BEGIN/END 마커가 이 파일의 본문을 감쌉니다.

## 실제 표 보기

현재 상위 10개는 [`README.md`](../../README.md) 상단에 있으며 4시간마다 다시 생성됩니다.

## 다음에 읽을 문서

- [`3-top-cwes-explained.md`](./3-top-cwes-explained.md) — CWE 열이 실제로 담고 있는 의미
- [`4-yearly-stats-explained.md`](./4-yearly-stats-explained.md) — "CVE는 얼마나 빠르게 늘고 있는가?" 표
- [`5-using-the-data.md`](./5-using-the-data.md) — 특정 CVE ID 가져오기 또는 CWE로 필터링하기
