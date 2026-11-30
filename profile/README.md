# SHERLOG

> 흩어진 설비 로그를 모으고, 핵심 오류를 발견하고, 원인 확인 지점을 추적하는 Windows 사후 로그 분석 프로그램

<p align="center">
  <img src="https://raw.githubusercontent.com/B107-Team-Holmes/.github/main/profile/assets/brand/sherlog-logo.png" alt="SHERLOG" width="420" />
</p>

<p align="center"><strong>SEMES Hidden Error Resolver + Log</strong><br />모으고, 발견하고, 추적합니다.</p>

---

## 📌 목차

- [SHERLOG](#sherlog)
  - [📌 목차](#-목차)
  - [🔍 서비스 소개](#-서비스-소개)
  - [💡 기획 배경](#-기획-배경)
  - [📋 프로젝트 개요](#-프로젝트-개요)
  - [🕵️ 팀원 소개](#️-팀원-소개)
  - [✨ 주요 기능](#-주요-기능)
    - [🗂 모듈 등록과 새 분석](#-모듈-등록과-새-분석)
    - [🤖 AI 파싱 프로파일 생성](#-ai-파싱-프로파일-생성)
    - [⏱ 공정 분석과 실행 흐름 타임라인](#-공정-분석과-실행-흐름-타임라인)
    - [🚨 이상 분석과 AI 사건 원인 분석](#-이상-분석과-ai-사건-원인-분석)
    - [📊 정상 기준 비교 히트맵](#-정상-기준-비교-히트맵)
    - [🔀 패치 비교·모듈 비교](#-패치-비교모듈-비교)
  - [🛠 기술 스택](#-기술-스택)
  - [🏗 시스템 아키텍처](#-시스템-아키텍처)
  - [🗄 ERD](#-erd)
  - [📡 API 구성](#-api-구성)
  - [🔬 핵심 기술 상세](#-핵심-기술-상세)
    - [LLM 보조형 파싱 프로파일 생성](#llm-보조형-파싱-프로파일-생성)
    - [Run–End 페어링과 실행 흐름 복원](#runend-페어링과-실행-흐름-복원)
    - [오류 후보 판정과 근거](#오류-후보-판정과-근거)
    - [정상 기준 기반 편차 탐지](#정상-기준-기반-편차-탐지)
    - [근거 기반 AI 사건 원인 분석](#근거-기반-ai-사건-원인-분석)
    - [대용량 로그 처리와 오프라인 데스크톱 배포](#대용량-로그-처리와-오프라인-데스크톱-배포)
    - [GitLab CI/CD와 배포 파이프라인](#gitlab-cicd와-배포-파이프라인)

## 🔍 서비스 소개

**SHERLOG**는 반도체 설비에서 생성되는 여러 로그를 하나의 실행 흐름으로 복원하고, 이미 발생한 사건에서 **핵심 오류와 특이사항을 선별해 엔지니어가 확인할 시점과 로그 범위를 좁혀 주는** Windows 기반 사후 로그 분석 프로그램입니다.

Sequence·Submodule·Alarm 로그를 공통 이벤트로 변환해 Process–Step–Function 단위로 연결하고, 정상 패턴과 비교해 오류 후보를 찾습니다. LLM은 새 로그 형식의 파싱 규칙 후보를 제안하고, 선택한 사건의 예상 원인 지점과 추가 확인 사항을 설명합니다. 모든 결과에는 **파일명 · Timestamp · 행 번호** 근거가 함께 제공되며, 로그에 기록되지 않은 하드웨어 원인은 확정하지 않습니다.

## 💡 기획 배경

설비 장애가 발생하면 엔지니어는 Module·Submodule·시간별로 흩어진 로그 파일을 직접 찾아 연결하고, 수많은 알람 중 실제로 분석이 필요한 오류를 가려내야 합니다. 처음 발견한 알람이 실제 원인이 아닌 경우도 많습니다.

| Pain Point | 현업의 어려움 | SHERLOG의 해결 방식 |
| --- | --- | --- |
| **필요한 로그를 찾기 어렵다** | 여러 폴더·파일에 흩어진 로그를 사람이 직접 찾아 연결 | 로그를 공통 이벤트로 변환하고 실행 단위로 자동 연결 |
| **알람만으로는 진짜 이상을 알 수 없다** | 많은 알람 중 먼저 볼 핵심 오류를 가려내야 함 | 정상 패턴과 비교해 핵심 오류·특이사항을 선별 |
| **처음 발견한 알람이 원인은 아니다** | 오류 전후 로그 범위와 확인 지점을 다시 찾아야 함 | 오류 전후 흐름을 추적해 예상 원인 지점과 근거 로그 제시 |

SHERLOG는 실시간 감시기가 아니라, 문제 발생·SW 패치·정기 점검처럼 **분석이 필요한 시점에 엔지니어가 실행하는 도구**를 목표로 합니다.

## 📋 프로젝트 개요

| 항목 | 내용 |
| --- | --- |
| 프로젝트명 | SHERLOG (SEMES Hidden Error Resolver + Log) |
| 프로젝트 유형 | 반도체 설비 사후 로그 분석 데스크톱 프로그램 |
| 개발 기간 | `2026.10 ~ 2026.11` |
| 개발 인원 | 6명 (FE 2 · BE 2 · AI 1 · DATA 1) |
| 플랫폼 | Windows Desktop (Electron) |
| 실행 환경 | Windows 10 이상, 오프라인 설치본 (Python 런타임 동봉) |

## 🕵️ 팀원 소개

<table>
  <tr>
    <td align="center" valign="top" width="33%">
      <img src="https://raw.githubusercontent.com/B107-Team-Holmes/.github/main/profile/assets/team/lee-eojin-sherlock.png" alt="이어진 프로필" width="160" /><br />
      <strong>이어진</strong><br />팀장 · BE<br />
      <a href="https://github.com/win929">@win929</a><br /><br />
      FastAPI·SQLite 애플리케이션 플랫폼<br />분석 작업 실행기·Electron 연동<br />Windows 백엔드 패키징
    </td>
    <td align="center" valign="top" width="33%">
      <img src="https://raw.githubusercontent.com/B107-Team-Holmes/.github/main/profile/assets/team/kang-hyeonji-sherlock.png" alt="강현지 프로필" width="160" /><br />
      <strong>강현지</strong><br />BE · Infra<br />
      <a href="https://github.com/hyunjeekang">@hyunjeekang</a><br /><br />
      Run–End 페어링·실행 흐름 복원<br />정상 기준·오류 후보·비교 분석<br />GitLab CI/CD·설치본 배포
    </td>
    <td align="center" valign="top" width="33%">
      <img src="https://raw.githubusercontent.com/B107-Team-Holmes/.github/main/profile/assets/team/jeong-uichan-sherlock.png" alt="정의찬 프로필" width="160" /><br />
      <strong>정의찬</strong><br />AI<br />
      <a href="https://github.com/uichan01">@uichan01</a><br /><br />
      LLM 파싱 프로파일 생성<br />근거 기반 사건 원인 분석<br />구조화 응답·인용 검증
    </td>
  </tr>
  <tr>
    <td align="center" valign="top" width="33%">
      <img src="https://raw.githubusercontent.com/B107-Team-Holmes/.github/main/profile/assets/team/geum-junyeong-sherlock.png" alt="금준영 프로필" width="160" /><br />
      <strong>금준영</strong><br />DATA<br />
      <a href="https://github.com/ssafy1530302">@ssafy1530302</a><br /><br />
      로그 파싱·공통 이벤트 변환<br />파싱 프로파일 설계·검증<br />데이터 품질 검사
    </td>
    <td align="center" valign="top" width="33%">
      <img src="https://raw.githubusercontent.com/B107-Team-Holmes/.github/main/profile/assets/team/ha-suyeon-sherlock.png" alt="하수연 프로필" width="160" /><br />
      <strong>하수연</strong><br />FE<br /><br /><br />
      Electron 앱 셸·새 분석 흐름<br />모듈 등록·파싱 프로파일 화면<br />분석 진행·작업 상태
    </td>
    <td align="center" valign="top" width="33%">
      <img src="https://raw.githubusercontent.com/B107-Team-Holmes/.github/main/profile/assets/team/park-gyuyeon-sherlock.png" alt="박규연 프로필" width="160" /><br />
      <strong>박규연</strong><br />FE<br />
      <a href="https://github.com/babagyuya">@babagyuya</a><br /><br />
      분석 결과·타임라인·이상 분석 화면<br />정상 기준·패치·모듈 비교 화면<br />원문 로그 근거 뷰어
    </td>
  </tr>
</table>

## ✨ 주요 기능

### 🗂 모듈 등록과 새 분석

> 로그 루트 폴더를 고르면 설비·PM 모듈 후보를 찾아 한 번에 등록합니다. 새 분석은 **로그 선택 → 읽는 방법(파싱 프로파일) → 비교 기준 → 확인** 4단계로 진행하고, 홈에서 진행 중인 작업과 지난 분석 이력을 달력과 함께 확인합니다.

| 홈 · 분석 이력 |
| --- |
| <img src="https://raw.githubusercontent.com/B107-Team-Holmes/.github/main/profile/assets/screens/home-analysis-history.png" alt="홈 분석 이력 화면" /> |

### 🤖 AI 파싱 프로파일 생성

> 새로운 형식의 로그도 개발자가 정규식을 처음부터 작성하지 않도록, 표본 로그를 고르면 LLM이 **파싱 규칙 후보**를 만듭니다. 서버가 표본과 선택 기간 전체를 시험 파싱해 검증하고, 엔지니어가 검토·승인한 프로파일만 분석에 사용합니다.

| AI 프로파일 생성 |
| --- |
| <img src="https://raw.githubusercontent.com/B107-Team-Holmes/.github/main/profile/assets/screens/ai-profile-generation.png" alt="AI 프로파일 생성 화면" /> |

### ⏱ 공정 분석과 실행 흐름 타임라인

> 하루치 로그를 공정(PROC·POST) 단위로 복원해 웨이퍼별 중단·주의·특이사항을 요약합니다. 공정을 열면 Sequence·Submodule 로그가 하나의 시간축으로 합쳐진 **통합 타임라인**과 원문 근거를 바로 확인할 수 있습니다.

| 공정 분석 결과 | 공정 타임라인 |
| --- | --- |
| <img src="https://raw.githubusercontent.com/B107-Team-Holmes/.github/main/profile/assets/screens/process-results.png" alt="공정 분석 결과 화면" /> | <img src="https://raw.githubusercontent.com/B107-Team-Holmes/.github/main/profile/assets/screens/process-timeline.png" alt="공정 타임라인 화면" /> |

### 🚨 이상 분석과 AI 사건 원인 분석

> 알람·ERROR·ABORTED·정상 대비 편차를 **오류 후보**로 모아 시간 분포와 함께 보여 줍니다. 사건을 골라 AI 해석을 요청하면 예상 원인 후보, 근거 강도, 우선 조사 위치를 **원문 파일·행 번호 근거**와 함께 제시합니다.

| 이상 분석 | AI 사건 원인 분석 |
| --- | --- |
| <img src="https://raw.githubusercontent.com/B107-Team-Holmes/.github/main/profile/assets/screens/anomaly-analysis.png" alt="이상 분석 화면" /> | <img src="https://raw.githubusercontent.com/B107-Team-Holmes/.github/main/profile/assets/screens/ai-incident-result.png" alt="AI 사건 원인 분석 화면" /> |

### 📊 정상 기준 비교 히트맵

> 정상 공정들을 골라 Step별 수행 시간·센서 파라미터의 **정상 기준**(평균·표준편차·허용 범위)을 만들고, 분석한 공정이 기준에서 얼마나 벗어났는지 −3σ ~ +3σ 히트맵으로 보여 줍니다.

| 기준 비교 · 실행별 히트맵 |
| --- |
| <img src="https://raw.githubusercontent.com/B107-Team-Holmes/.github/main/profile/assets/screens/baseline-heatmap.png" alt="정상 기준 히트맵 화면" /> |

### 🔀 패치 비교·모듈 비교

> SW 패치·정기 점검 **전후(A/B)** 의 공정·Step 수행 시간과 새로 나타난 알람을 비교하고, 같은 레시피를 서로 다른 설비·모듈에서 수행한 공정끼리 나란히 비교합니다.

| 패치 비교 | 모듈 비교 |
| --- | --- |
| <img src="https://raw.githubusercontent.com/B107-Team-Holmes/.github/main/profile/assets/screens/patch-comparison.png" alt="패치 비교 화면" /> | <img src="https://raw.githubusercontent.com/B107-Team-Holmes/.github/main/profile/assets/screens/module-comparison.png" alt="모듈 비교 화면" /> |

## 🛠 기술 스택

| 분류 | 기술 |
| --- | --- |
| **Desktop** | <img src="https://img.shields.io/badge/Electron-45-47848F?style=for-the-badge&logo=electron&logoColor=white" alt="Electron 45" /> <img src="https://img.shields.io/badge/electron--vite-6-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="electron-vite 6" /> <img src="https://img.shields.io/badge/Electron%20Builder-26-47848F?style=for-the-badge&logo=electron&logoColor=white" alt="Electron Builder 26" /> |
| **Frontend** | <img src="https://img.shields.io/badge/React-19.3-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React 19.3" /> <img src="https://img.shields.io/badge/TypeScript-7.0-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript 7.0" /> <img src="https://img.shields.io/badge/Vite-8.3-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite 8.3" /> |
| **Backend** | <img src="https://img.shields.io/badge/Python-3.14-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python 3.14" /> <img src="https://img.shields.io/badge/FastAPI-0.162-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI 0.162" /> <img src="https://img.shields.io/badge/Uvicorn-0.54-499848?style=for-the-badge&logo=gunicorn&logoColor=white" alt="Uvicorn 0.54" /> <img src="https://img.shields.io/badge/Pydantic-2.14-E92063?style=for-the-badge&logo=pydantic&logoColor=white" alt="Pydantic 2.14" /> |
| **Database** | <img src="https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite" /> |
| **AI · LLM** | <img src="https://img.shields.io/badge/OpenAI%20Compatible%20API-gpt--4o-412991?style=for-the-badge&logo=openai&logoColor=white" alt="OpenAI 호환 API gpt-4o" /> <img src="https://img.shields.io/badge/Structured%20Output-JSON%20Schema-000000?style=for-the-badge&logo=json&logoColor=white" alt="JSON Schema" /> <img src="https://img.shields.io/badge/tiktoken-0.14-412991?style=for-the-badge" alt="tiktoken 0.14" /> |
| **Test** | <img src="https://img.shields.io/badge/pytest-9.1-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white" alt="pytest 9.1" /> <img src="https://img.shields.io/badge/OpenAPI-6BA539?style=for-the-badge&logo=openapiinitiative&logoColor=white" alt="OpenAPI" /> |
| **Infra · Collaboration** | <img src="https://img.shields.io/badge/GitLab%20CI-FC6D26?style=for-the-badge&logo=gitlab&logoColor=white" alt="GitLab CI" /> <img src="https://img.shields.io/badge/AWS%20EC2-FF9900?style=for-the-badge&logo=amazonec2&logoColor=white" alt="AWS EC2" /> <img src="https://img.shields.io/badge/Jira-0052CC?style=for-the-badge&logo=jira&logoColor=white" alt="Jira" /> <img src="https://img.shields.io/badge/Mattermost-0058CC?style=for-the-badge&logo=mattermost&logoColor=white" alt="Mattermost" /> |

## 🏗 시스템 아키텍처

```mermaid
flowchart LR
    subgraph PC["Windows PC · 오프라인 설치본"]
        direction LR
        UI["Electron + React<br/>데스크톱 UI"]
        API["FastAPI 로컬 엔진<br/>(동봉 Python)"]
        subgraph ENGINE["분석 파이프라인"]
            direction TB
            DATA["DATA<br/>파싱·공통 이벤트 변환"]
            BE2["BE 2<br/>Run–End 페어링·실행 흐름 복원<br/>정상 기준·오류 후보·비교"]
            AI["AI<br/>프로파일 생성·사건 원인 분석<br/>인용 검증"]
        end
        DB[("SQLite<br/>결과 DB")]
        LOGS[/"설비 로그 폴더<br/>(읽기 전용)"/]
    end
    LLM["사내 LLM<br/>OpenAI 호환 API"]

    UI <-->|"IPC bridge · HTTP"| API
    API --> DATA --> BE2 --> DB
    LOGS --> DATA
    API -->|"사용자 명시 요청 시"| AI
    AI <--> LLM
    AI --> DB
```

- **Desktop**: Electron 앱이 동봉한 Python FastAPI 엔진을 실행·종료하며 로컬 HTTP로 통신
- **DATA**: 승인된 파싱 프로파일로 Sequence·Submodule·Alarm 로그를 공통 이벤트(`ParsedEvent`)로 변환, 원문 위치 보존
- **BE 2**: Run–End 페어링, Process–Step–Function 계층 복원, 정상 기준 대비 편차와 오류 후보 계산
- **AI**: 사용자가 요청한 경우에만 LLM을 호출하며, 응답의 파일·행·수치 인용을 코드로 검증
- **Storage**: 분석 결과·근거·AI 응답을 로컬 SQLite에 저장, 원본 로그는 수정하지 않음

## 🗄 ERD

![SHERLOG ERD](https://raw.githubusercontent.com/B107-Team-Holmes/.github/main/profile/assets/architecture/SHERLOG_ERD.png)

| 도메인 | 주요 테이블 | 설명 |
| --- | --- | --- |
| 파싱 | `parsing_profile` | 로그 종류별 파싱 규칙과 버전·승인 상태 |
| 작업 | `analysis_job`, `log_file` | 분석 작업과 처리한 로그 파일 |
| 이벤트 | `parsed_event`, `event_link` | 공통 이벤트와 이벤트 간 연결 |
| 실행 | `execution` | Process–Step–Function 실행 계층 |
| 정상 기준 | `normal_baseline`, `baseline_execution` | 정상 통계와 학습 표본 공정 |
| 사건 | `incident`, `incident_evidence` | 오류 후보와 원문 근거 |
| AI | `ai_analysis`, `error_dictionary` | AI 해석 결과와 오류 사전 |

## 📡 API 구성

로컬 FastAPI 엔진이 OpenAPI 계약으로 정의된 HTTP 동작을 제공하며, Electron 앱은 고정 bridge를 통해서만 호출합니다.

| 영역 | 대표 기능 |
| --- | --- |
| 설정·모듈 | 로그 루트 모듈 탐색, 모듈·알람 경로 등록, 날짜·파일 조회 |
| 파싱 프로파일 | 프로파일 조회·검증·승인, AI 프로파일 후보 생성 |
| 분석 작업 | 작업 생성·취소·진행률, 대기열, 파일별 처리 상태 |
| 결과 | 공정 요약·실행 목록, 통합 타임라인, 이벤트·원문 조회, CSV 내보내기 |
| 사건·AI | 오류 후보 목록·시간 분포, 사건 상세, AI 원인 분석 요청·조회 |
| 비교 | 정상 기준 생성·비교, 모듈 비교, 패치 비교 |
| 이력 | 분석 이력 조회·삭제, 보관 정리 |

## 🔬 핵심 기술 상세

### LLM 보조형 파싱 프로파일 생성

새 로그 형식마다 파서를 직접 작성하는 부담을 줄이기 위해, LLM이 규칙 후보를 만들고 **코드가 검증**하는 구조로 설계했습니다.

```text
표본 자동 선택 (Sequence · Submodule · Alarm)
  → 문장 모양별 원문 묶음 → 로그 종류별 규칙 생성
  → 표본 200줄 검증 → 선택 기간 전체 시험 파싱
  → 실패 원문 피드백으로 규칙 부분 수정 (최대 5회)
  → 엔지니어 검토·승인 → 버전 저장·재사용
```

| 핵심 구현 | 적용 내용 |
| :-- | :-- |
| 원문 기반 템플릿 | 모델이 쓴 문구 대신 원문 캡처로 템플릿을 구성해 재작성 오타를 방지 |
| 실패 규칙만 패치 | 검증에 실패한 규칙만 원문·추출값과 함께 다시 요청 |
| 토큰 예산 관리 | 호출당 입력 토큰 상한과 잘린 응답 재시도로 사내 LLM 한도 안에서 동작 |
| 사용자 승인 | 생성 결과를 바로 적용하지 않고 검증 결과와 함께 검토 후 승인 |

시연 데이터 기준 AI 프로파일 생성에 약 48초가 걸렸고, 선택 기간 전체에서 **미파싱 0줄**을 확인했습니다.

### Run–End 페어링과 실행 흐름 복원

정규화된 이벤트의 시작(Run)과 종료(End)를 짝지어 Process–Step–Function 계층을 복원합니다. 설비 로그에는 실행 ID가 없으므로 **(층, PM, Submodule, 함수 이름)** 이 같은 Run·End끼리만 짝짓고, Subfunction은 부모 Function 안에서만 찾습니다.

| 순서 | 정렬 기준 | 쓰는 곳 |
| :-- | :-- | :-- |
| 타임라인 순서 | 시각 → 파일 → 원문 위치 | 화면 타임라인·CSV |
| 복원 순서 | 같은 로그 흐름의 **원문 기록 순서** (파일 순 → byte offset) | Run–End 짝·계층·귀속 |

시각이 거꾸로 가도 줄 순서는 바꾸지 않고 역전만 표시합니다. 중간 시간 파일이 빠지면 기록이 없었는지 파일을 잃었는지 로그로 알 수 없으므로 흐름을 잇지 않고 끊습니다.

| 짝 상태 | 판정 조건 | 수행 시간 |
| :-- | :-- | :-- |
| `paired` | 실제 End가 있음. 같은 키에서 아직 열린 Run 중 **가장 최근 것**과 짝 (스택) | Run → End |
| `boundary_only` | 자기 End는 없지만 확인된 상위 종료가 닫음 (부모 Function End, 다음 Step) | Run → 경계 |
| `missing_end` | 끝까지 관측했는데 End가 없음 | 계산 안 함 |
| `range_cut` | 선택 범위 끝·빠진 시간 파일로 관측이 잘려 End를 못 봄 | 계산 안 함 |
| `duplicate_run` | 같은 키의 더 늦은 Run이 있는데 이 Run만 열린 채 남음 | 계산 안 함 |
| `orphan_end` | End만 있고 맞는 Run이 없음. 가상 Run·시작 시각을 만들지 않음 | 계산 안 함 |

- **겹친 실행은 스택(LIFO)으로**: 같은 함수가 겹쳐 실행된 더미 로그에서 단순 순차로 짝지으면 실제 ABORTED 실행 하나가 사라지는 것을 확인하고, End를 가장 최근에 열린 Run과 짝짓도록 정했습니다.
- **End 미기록 10분 규칙**: `missing_end` 실행에만, 마지막 귀속 기록부터 관측 끝까지 10분 이상 비면 '시간 기반 누락 후보'라는 확신도를 붙입니다. 실제 End가 있으면 오래 걸려도 후보가 아닙니다.
- **상태 축 분리**: 짝 상태 · End 상태(원문 그대로) · 웨이퍼 표시 · AI 최종 분류를 섞지 않고, 계산할 수 없는 값은 0이 아니라 `null`과 이유(`end_not_recorded`, `negative_duration` 등)로 남깁니다.

Function은 같은 PM sequence 로그의 기록 순서로 Step에 연결해 공정 타임라인에서 그 Step이 호출한 Submodule 기록(센서값 등)을 함께 보여 줍니다.

### 오류 후보 판정과 근거

수많은 알람·ERROR 중 먼저 볼 것을 코드 규칙으로 **오류 후보**와 수치 근거로 만들고, 핵심 오류·특이사항 같은 최종 분류는 AI가 정합니다. 근거 줄이 없는 사건은 만들지 않으며, 사건 ID는 `규칙 ID:기준 줄`이라 같은 입력이면 사건·근거·수치가 항상 같습니다.

| 유형 | 규칙 | 기준 줄 · 한 사건으로 묶는 범위 |
| :-- | :-- | :-- |
| error | 공정·Function 중단 (ABORTED) | End ABORTED 줄 · 그 실행의 ERROR·결과 줄, 호출 관계로 확인된 Function |
| error | ERROR 줄 | 첫 ERROR 줄 · 같은 실행 + 같은 문장 틀의 ERROR |
| alarm | 알람 구간 | 첫 ACT · 같은 PM·알람 ID의 ACT부터 첫 CLR까지 |
| structure | End 미기록 · 고아 End · 중복 Run · Subfunction End 누락 · PROC 뒤 POST 없음 | Run–End 짝 결과 그대로 |
| duration | 수행 시간 편차 | 정상 기준 평균 대비 **5% 초과** 항목을 공정당 하나로 |
| parameter | 센서 값 범위 이탈 | 공정 시간 안 센서 평균이 정상 기준 허용 범위 밖 |

- **근거 역할**: 사건마다 기준 줄(trigger) 1개와 묶인 줄(related), 앞선 WARN(preceding), 실행 경계(boundary)를 원문 위치와 함께 저장합니다.
- **알람 연결의 확신도 구분**: 중단 실행에 귀속된 알람은 `attributed`, 같은 PM에서 시각만 겹치는 알람은 `time_only`로 나눠 적고, `time_only`는 원인으로 확정하지 않습니다.
- **반복 묶음**: 하루 206만 줄에서 같은 Function 중단이 반복돼 후보가 43,140개 나오던 것을, 공정 밖 반복을 하나로 묶고 반복 수를 붙여 **686개**로 줄였습니다.

### 정상 기준 기반 편차 탐지

엔지니어가 고른 정상 공정들로 Step별 수행 시간과 센서 파라미터의 평균·표준편차·허용 범위를 계산해 **정상 기준**으로 저장합니다. 분석한 공정은 같은 레시피·공정 종류·프로파일 버전의 기준과 비교해 σ 단위 편차를 계산하고, 정상일 때는 나타나지 않던 알람·WARN/ERROR 문장 틀도 함께 찾아냅니다.

### 근거 기반 AI 사건 원인 분석

전체 로그를 무작정 LLM에 보내지 않고, 사건 단위로 관련 실행·주변 기록·정상 대비 차이를 구성해 전달합니다.

```text
선택 사건 + 실행 문맥 + 정상 기준 통계
  → 탐색 라운드 (필요한 원문을 모델이 추가 조회)
  → 원인 후보 · 근거 강도 · 우선 조사 위치 생성
  → 파일·행·Timestamp·수치 인용을 원문과 대조 검증
  → 실패 시 1회 교정 또는 '원인 미확인'으로 보수적 표시
```

| 원칙 | 적용 내용 |
| :-- | :-- |
| 계산은 코드, 해석은 LLM | 수행 시간·빈도·편차는 코드가 계산하고 LLM은 문맥을 설명 |
| 원인 확정 금지 | 로그에 없는 HW 원인은 확정하지 않고 '로그만으로 판단 불가'와 확인할 장치·시점을 안내 |
| 명시 요청 | 파일 처리 중에는 AI를 호출하지 않고 사용자가 요청한 사건만 분석 |
| 자원 제한 | 탐색 라운드·전체 시간·요청당 토큰 상한을 두어 사내 LLM 환경에서 안정적으로 동작 |

### 대용량 로그 처리와 오프라인 데스크톱 배포

| 핵심 구현 | 적용 내용 |
| :-- | :-- |
| 병렬 분석 대기열 | 최대 3개 분석을 동시에 실행하고 나머지는 접수 순으로 대기, SQLite는 단일 writer로 배치 저장 |
| 파일 단위 격리 | 크기 상한을 넘거나 읽지 못한 파일만 분석에서 제외하고 사유를 결과에 표시 |
| 대용량 검증 | 하루치 약 2,200개 파일·200만 줄 규모에서 단계별 파일·줄·실행·사건 수 일치를 확인 |
| 저장 병목 개선 | 저장 단계를 트랜잭션별로 나눠 재서 시각 순서 인덱스의 쓰기 증폭(약 1GB DB에 20GB 기록)을 원인으로 찾고, 실행 귀속 인덱스를 부분 인덱스로 바꾸고 파일당 쓰기 트랜잭션을 줄여 이벤트 저장의 디스크 쓰기를 **약 14.4GB → 5.3GB**로 줄임 |
| 오프라인 설치본 | Electron Builder로 Windows embeddable Python을 동봉한 설치 파일을 생성 |
| 안전한 진단 로그 | 오류 코드·개수·시간만 기록하고 로그 원문·경로·키·프롬프트는 남기지 않음 |

### GitLab CI/CD와 배포 파이프라인

MR마다 테스트·보안 검사·AI 리뷰를 돌리고, `dev`에 병합되면 EC2 웹 미리보기를 다시 띄워 팀원이 exe 빌드 없이 최신 기능을 확인합니다. 버전 태그를 달면 오프라인 Windows 설치 파일까지 만들어 Package Registry에 올립니다.

```mermaid
flowchart LR
    FEAT["feat/* 브랜치"] -->|MR 생성·push| MR
    subgraph MR["MR 파이프라인"]
        direction TB
        C1["api-contract<br/>API 계약 검사"]
        C2["backend · frontend<br/>바뀐 경로만 테스트"]
        C3["secrets<br/>키·실제 로그 유출 차단"]
        C4["ai-review<br/>AI 코드리뷰 댓글"]
    end
    MR -->|"Pipelines must succeed"| DEV["dev 병합"]
    DEV --> SAME["tested-in-mr<br/>MR과 같으면 재테스트 생략"]
    SAME --> PREVIEW["preview-deploy<br/>EC2 웹 미리보기"]
    DEV --> SLOW["backend-slow<br/>오래 걸리는 테스트"]
    TAG["v* 태그"] --> PKG["package-backend → package-windows<br/>Python 동봉 NSIS 설치 파일"]
    PREVIEW --> MM["Mattermost 결과 카드"]
    SLOW -->|실패 시| MM
```

| 검사 | 하는 일 | 병합 |
| :-- | :-- | :-- |
| 보호 브랜치 · Pipelines must succeed | `dev`·`main` 직접 push 금지, MR 파이프라인이 통과해야 병합 | 차단 |
| `api-contract` | OpenAPI 계약·참고 조회 검사, CI 스크립트 테스트 (항상 실행) | 차단 |
| `backend` · `frontend` | pytest 1,600여 개 / 모델 테스트·타입 검사·빌드. `rules: changes`로 바뀐 경로에만 실행 | 차단 |
| `secrets` | gitleaks로 키·토큰 검사 + 허용된 합성 로그 경로 밖 `*.log` 추가 차단 (실제 설비 로그 유출 방지) | 차단 |
| `windows-backend-bundle` | Linux에서 Windows 백엔드 번들 조립·해시·오프라인 재조립 검사 | 차단 |
| `ai-review` | Claude가 문제 후보를 찾고, 후보마다 코드에서 다시 검증한 지적만 MR 댓글 하나로 | 경고만 |
| `backend-slow` | 1초 넘는 테스트·CSV 10만 행·로그 생성기 시나리오 e2e | 경고만 (`dev` 실패 시 알림) |

- **러너 분리**: 테스트용 docker 러너와 배포용 shell 러너(Protected, 보호 브랜치 잡만)를 나눠 배포가 테스트 대기열 뒤에 줄 서지 않게 하고, 같은 MR에 새 push가 오면 옛 파이프라인을 자동 취소합니다.
- **되돌리기**: 미리보기가 깨지면 GitLab Environments에서 이전 배포로 Rollback합니다.
- 병합이 몰린 기간에는 BE 테스트를 `dev` 병합 뒤로 미루는 스위치(`SKIP_BE_TESTS_IN_MR`)를 썼습니다.

---

<p align="center"><strong>SHERLOG — 모으고, 발견하고, 추적합니다.</strong></p>
