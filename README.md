<div align="center">

# WATTever
### 태양광·ESS 연계 FEMS 솔루션

15분 피크를 미리 보고 ESS 충전·방전을 추천해 공장 전기요금을 줄이는 에너지 관리 시스템

현대위아 창원1공장 전기요금 절감 적용 시나리오 (SFaaS PROJECT)

현대오토에버 모빌리티 SW스쿨 스마트팩토리 2조 와트에버 (2026.11.11 ~ 11.24)

<img src="presentation/screenshots/demo_peak_response.gif" width="820" alt="피크 대응 시연 화면">

예상 피크 경고 → ESS 방전 추천 적용 → 정상 복귀 → 설비 모니터링에서 원인 구역 확인 (시연 시나리오)

[시연 영상](https://www.youtube.com/watch?v=UBxUccKGEMU) · [발표 자료 (PDF)](presentation/2조_SFaaS.pdf)

</div>

## 프로젝트 요약

- 공장 하루 부하를 15분 단위로 예측해, 15분 피크가 목표를 넘기 전에 ESS 방전을 추천
- 피크 방어를 먼저 하고, 남는 배터리 용량으로 싼 시간 충전·비싼 시간 방전
- 운영자가 추천을 적용하거나 넘기고, 결과를 이력·월간 성적표로 확인
- 태양광(1,000 kW)과 ESS(1,000 kWh / 500 kW)는 가상 설비, 실측은 실습용 인버터 1대
- 내 담당: 프론트엔드 화면 설계·구현, 실제 API·실시간 갱신 연결 ([9. 내 담당](#9-내-담당-프론트엔드))
- 실행 방법: [docs/1-getting-started.md](docs/1-getting-started.md)

| 항목 | 결과 |
|---|---|
| 1년 최고 15분 피크 | 2,383 → 1,994 kW (시간표 ESS 대비 389 kW 낮춤) |
| 목표(1,800 kW)를 넘은 15분 구간 | 2,746개 → 187개 (93% 감소) |
| 1년 전기요금 | 3,236만 원 절감 추정 (시간표 ESS 대비, [비교 조건](#6-결과)) |
| 기능 구현 | 기능정의서 71개 중 56개 |
| 통합 테스트 | 시나리오 10개 모두 통과 |

## 목차

1. [개발 배경](#1-개발-배경)
2. [개발 목표](#2-개발-목표)
3. [시스템 아키텍처](#3-시스템-아키텍처)
4. [ESS 추천 로직](#4-ess-추천-로직)
5. [화면](#5-화면)
6. [결과](#6-결과)
7. [기술 스택](#7-기술-스택)
8. [팀 구성](#8-팀-구성)
9. [내 담당 (프론트엔드)](#9-내-담당-프론트엔드)
10. [프로젝트 소개 영상](#10-프로젝트-소개-영상)
11. [회고](#11-회고)
12. [관련 문서](#12-관련-문서)
13. [팀 README 원본 (개발 초기)](#13-팀-readme-원본-개발-초기)

## 1. 개발 배경

<img src="presentation/slides/slide_05.jpg" width="820" alt="프로젝트 배경">

- 늘어나는 태양광·ESS
  - 현대차그룹은 공장 지붕과 유휴부지에 태양광을 늘리고 ESS를 도입하는 중
  - 현대위아 국내 태양광 누적 용량 2025년 6,915 kW → 2028년 목표 11 MW, 전력 피크 관리를 과제로 꼽음
- 2026년 4월 요금 개편
  - 기본요금: 최대부하 시간에 방전하면 받던 ESS 특례 할인이 없어지고, 실제 15분 피크를 낮춘 만큼만 줄어듦
  - 전력량요금: 심야 충전·낮 방전의 차익이 줄고, 비싼 시간이 저녁으로 옮겨감
- 정해진 시간표대로 돌리는 ESS로는 기본요금과 전력량요금을 함께 줄이기 어려워짐

## 2. 개발 목표

<img src="presentation/slides/slide_06.jpg" width="820" alt="기존 운영의 한계와 해결 방향">

| 구분 | AS-IS: 시간표 ESS | TO-BE: WATTever |
|---|---|---|
| 운영 기준 | 싼 시간 충전, 비싼 시간 방전 (특례 할인) | 공장 하루 부하를 예측해 피크 시간을 미리 파악 |
| 피크 대응 | 비싼 시간 밖에 온 피크는 막지 못함 | 피크 방어 먼저, 남는 용량으로 시간대 차익 |

- 현재 요금 제도에서 전기요금이 가장 적게 나오는 충·방전 계획을 적용
- 핵심 기능 3가지
  - 하루 부하 예측: 15분 단위로 하루 부하를 예측하고, 목표 피크를 넘을 구간을 미리 판단
  - ESS 충·방전 추천: 부하·태양광·요금·배터리 잔량으로 충전·방전·대기를 추천
  - 요금·절감 분석: 피크 방어 결과와 기본요금·전력량요금 절감 추정
- 실제 설비를 제어하지 않고, 추천과 시뮬레이션으로 효과를 확인

## 3. 시스템 아키텍처

<img src="presentation/slides/slide_27.jpg" width="820" alt="시스템 아키텍처">

```mermaid
flowchart LR
    INV["인버터 + 모터<br/>LS iG5A, 실측 1대"] -->|"Modbus"| NR["Node-RED<br/>1초마다 수집"]
    EXT["외부 데이터<br/>공장 부하 CSV, 날씨 API"] --> DB
    NR -->|"1초 원본"| DB[("Supabase<br/>PostgreSQL, 메인")]
    NR -->|"이중 저장"| BK[("백업 DB<br/>PostgreSQL, Docker")]
    subgraph SERVER["서버 (Docker)"]
        SB["Spring Boot<br/>1분 집계, 가상 설비 5초,<br/>판단 엔진 1분, REST API"]
        AI["FastAPI AI 서버<br/>하루 부하 예측"]
    end
    DB <--> SB
    BK -.->|"메인 장애 시 전환"| SB
    SB <-->|"예측 요청 / 결과"| AI
    UI["Vue 3 + ECharts<br/>5초마다 조회"] -->|"REST"| SB
```

- 수집
  - 실습용 인버터 값을 Node-RED가 Modbus로 1초마다 읽어 DB에 바로 저장
  - 측정 전력을 공장 규모로 환산해 시연용 데이터로 사용
- 저장
  - Supabase(메인)와 로컬 백업 DB에 이중 저장, 메인 DB가 3번 연속 실패하면 백업 DB로 자동 전환
  - 1초 원본(하루 86,400줄)을 1분 집계(하루 1,440줄)로 줄여 화면에서 조회
- 서버
  - Spring Boot: 1분 집계, 가상 설비(태양광·배터리·한전 구매) 5초 계산, 판단 엔진 1분 실행
  - FastAPI: 하루 부하 예측 모델을 서빙하고 Spring Boot 요청에 예측 결과 반환
- 화면
  - Vue 3가 REST API를 5초마다 조회(폴링)
  - 전체를 Docker Compose로 실행

## 4. ESS 추천 로직

<table>
<tr>
<td width="50%"><img src="presentation/slides/slide_21.jpg" alt="24시간 계획과 15분 점검"></td>
<td width="50%"><img src="presentation/slides/slide_24.jpg" alt="추천 우선순위"></td>
</tr>
</table>

- 두 단계로 판단
  - 24시간 계획: 목표 피크 안에서 요금이 가장 적게 나오는 충·방전량 계산
  - 이번 15분 점검: 이번 구간 예상 피크가 방어선을 넘으면 넘는 만큼 추가 방전
  - 1분마다 지금 잔량과 최근 1시간 예측 오차를 반영해 다시 계산
- 위에서부터 차례로 검사해 처음 맞는 조건 하나로 추천

| 순위 | 규칙 | 동작 | 조건 |
|---|---|---|---|
| 1 | 피크 방어 | 방전 | 이번 15분 예상 피크가 방어선을 넘음 (잔량이 없으면 안전 제한으로 대기) |
| 2 | 고요금 방전 | 방전 | 하루 계획의 지금 칸이 방전 (요금 비싼 시간) |
| 3 | 잉여 충전 | 충전 | 태양광이 공장 소비보다 많아 남는 전기 |
| 4 | 저요금 충전 | 충전 | 싼 시간, 방어선을 넘지 않을 만큼만 |
| 5 | 대기 | - | 위 조건에 해당 없음 (추천 10 kW 미만도 대기) |

- AI 부하 예측
  - GBM(그래디언트 부스팅)을 UCI 철강 공장 15분 전력 데이터로 학습
  - 평균 예측은 요금 계획에, 상위 90% 예측(+200 kW 여유)은 피크 대비에 사용
- 운영 방식
  - 기본은 운영자 승인 모드: 화면에서 추천을 적용하거나 넘김
  - 자동 모드는 추천을 바로 적용 (시뮬레이션)

## 5. 화면

메뉴 5개, 페이지 7개. 라이트·다크 모드 지원.

- 피크 대응 시나리오: 평소 → 피크 초과 경고 → 방전 적용 → 설비 원인 확인 → 정상 복귀 → 이력 확인
- 월간 점검 시나리오: 추이 분석 → 전력 이력 → 월간 성적표 → 기준값 조정

<table>
<tr>
<td width="50%" align="center"><img src="presentation/screenshots/monitoring_normal.png"><br>통합: KPI 계기판, 예상 피크, ESS 추천, 오늘 전력, 이벤트 로그</td>
<td width="50%" align="center"><img src="presentation/screenshots/monitoring_discharging.png"><br>통합: 방전 155 kW 적용 후 예상 피크 1,548 → 1,425 kW</td>
</tr>
<tr>
<td align="center"><img src="presentation/screenshots/equipment_monitoring.png"><br>설비 모니터링: 전력 계통, 구역·설비별 전력으로 원인 확인</td>
<td align="center"><img src="presentation/screenshots/recommendation_history.png"><br>추천 이력: 추천 이유, 판단 근거, 처리 결과, 목표 달성 여부</td>
</tr>
<tr>
<td align="center"><img src="presentation/screenshots/trend_analysis.png"><br>추이 분석: 기간별 전력, 일별 최대 피크, 피크가 높았던 구간</td>
<td align="center"><img src="presentation/screenshots/power_history.png"><br>전력 이력: 15분 구간별 전력·요금 시간대 기록</td>
</tr>
<tr>
<td align="center"><img src="presentation/screenshots/monthly_report.png"><br>월간 성적표: 피크 방어 성공률, 전기요금 추정, 인쇄·PDF 저장</td>
<td align="center"><img src="presentation/screenshots/settings.png"><br>환경 설정: 목표 피크·배터리 기준값, 변경 기록</td>
</tr>
</table>

## 6. 결과

<img src="presentation/slides/slide_39.jpg" width="820" alt="절감 효과">

- 조건: 2025년 1년(15분 단위 35,040칸), 목표 피크 1,800 kW, 같은 배터리(1,000 kWh / 500 kW)로 비교
- 시간표 ESS: 경부하(22~08시)에 최대 출력 500 kW로 충전, 최대부하에 방전

| 항목 | 시간표 ESS | WATTever | 차이 |
|---|---:|---:|---:|
| 1년 최고 15분 피크 | 2,383 kW | 1,994 kW | 389 kW 낮춤 |
| 1,800 kW 넘은 15분 구간 | 2,746개 (365일) | 187개 (44일) | 93% 감소 |
| 기본요금 | 2억 3,788만 원 | 1억 9,855만 원 | 3,933만 원 감소 |
| 전력량요금 | 16억 6,463만 원 | 16억 7,160만 원 | 697만 원 증가 |
| 요금 합계 | 19억 251만 원 | 18억 7,015만 원 | **3,236만 원 감소** |

- 전력량요금은 매일 최대부하에 방전하는 시간표 ESS가 더 적지만, WATTever가 피크를 막아 기본요금이 더 크게 줄어 전체 요금이 적음
- 비교 조건에 따른 차이 (배터리 마모까지 넣은 순 요금, [절감 시뮬레이션](frontend/docs/simulation/ess-saving-simulation.md))
  - 위 시간표 ESS는 22시에 한꺼번에 충전해 밤마다 새 피크(2,383 kW)가 생기는 방식이라 차이가 크게 나옴: 3,356만 원
  - 충전·방전을 고르게 나눈 시간표와 비교하면 연 381만 원, ESS 없이 태양광만 쓸 때와 비교하면 연 1,417만 원
- 금액은 모두 추정 (부가세·기금·설치비 제외)
- 산출물: 기능정의서 기능 71개 중 56개 구현, REST API 21개, 통합테스트 10개(IT-01~10) 모두 통과

## 7. 기술 스택

| 구분 | 기술 |
|---|---|
| Frontend | Vue 3 (JavaScript), Vite, Pinia, Vue Router, ECharts |
| Backend | Spring Boot 4.1, Java 17, Spring Data JPA, Swagger (springdoc) |
| AI 서버 | FastAPI, scikit-learn (GBM 부하 예측) |
| Database | PostgreSQL (Supabase 메인 + Docker 백업 DB) |
| 수집 | Node-RED, Modbus, LS iG5A 인버터 |
| 배포 | Docker Compose |
| 협업 | GitHub Projects·Issues, AGENTS.md 기반 AI 협업 |

## 8. 팀 구성

| 이름 | 역할 | 담당 |
|---|---|---|
| 진수현 | PM | ESS 판단 엔진(계획·추천), AI 부하 예측 모델·서버 연동, 태양광 발전량 API, 요금표·기본요금 정책 |
| 허민엽 | 프론트엔드 | 화면 설계·구현, 실제 API·실시간 갱신 연결, ESS 추천 카드, 추이 분석 개편, 시연 시나리오 구성 |
| 한상원 | 프론트엔드 | 화면 고도화, 인버터 값 수집(Node-RED), 다크 모드, 통합 화면 계기판, 설비 모니터링 배치도·그래프 |
| 이도현 | 백엔드 | 백엔드·API 설계, 개발 환경·협업 규칙, REST API 21개 중 17개, 테스트 코드, 산출물 문서화 |
| 서원준 | 백엔드 | DB·시뮬레이터·인프라, Supabase, Docker 배포, DB 자동 전환, ESS 명령 연동, 조회량 절감 |

<img src="presentation/slides/slide_33.jpg" width="820" alt="AI 협업 방식">

- 일정은 GitHub Projects(로드맵·칸반), 문제는 GitHub Issues로 관리
- AI 협업
  - 5명의 AI가 같은 규칙 파일([AGENTS.md](AGENTS.md))을 읽고 작업
  - 여러 에이전트가 API와 화면을 나눠 점검하고, 검증 에이전트가 틀린 보고를 걸러 냄
  - 남은 문제는 GitHub 이슈로 올려 담당자가 수정

## 9. 내 담당 (프론트엔드)

화면 7개를 설계하고 구현했습니다. 통합, 설비 모니터링, 추이 분석, 월간 성적표, 추천 이력, 환경 설정, 피크 분석(나중에 추이 분석에 합침)입니다. 전력 이력 화면은 이도현, 다크 모드와 계기판 고도화는 한상원 담당입니다. merge를 뺀 커밋은 팀 전체 251개 중 125개입니다.

### 주요 구현

- 가짜 백엔드로 먼저 개발하고 실제 API로 교체
  - 백엔드가 나오기 전 실제 응답과 같은 모양의 가짜 백엔드([fakeBackend.js](frontend/src/api/fakeBackend.js))를 만들어 화면을 먼저 개발
  - 팀 API 명세와 화면의 차이를 [문서](frontend/docs/api-spec-diff.md)로 정리하고, 화면에서 쓰는 API 13개를 사흘(11.17~19) 동안 실제 백엔드에 연결
  - 시연 영상 촬영용 `?fake` 모드: 개발 서버에서만 요청을 가로채 "피크 급증" 시나리오를 재생 (빌드 결과물에는 들어가지 않음, [사용법](frontend/docs/fake-backend-mode.md))
- 실시간 갱신(5초 폴링) 안정화
  - 최신 상태는 공통 틀에서 한 번만 받고, 앞 요청이 끝나지 않았으면 다음 조회를 건너뜀
  - 탭이 숨겨지면 폴링을 멈춰 공용 DB(Supabase) 조회량을 줄임
  - 늦게 도착한 이전 응답이 새 결과를 덮지 않게 요청 번호로 가장 최근 응답만 반영
  - 서버 연결이 끊기거나 새 기록이 3분 넘게 멈추면 모든 화면 위에 알림, 끊겨도 마지막 값은 그대로 표시
- ESS 추천 카드 개편
  - "지금 상태인지 추천인지 헷갈린다"는 피드백을 받아 `현재 → 추천` 두 칸으로 나눔
  - 시안 6개(A~F)를 비교한 뒤 F안으로 결정
- 추이 분석 개편
  - 피크 분석 화면을 추이 분석에 합침: 일별 최대 피크, 피크가 높았던 구간 표, 목표 초과 요약
  - 하절기·동절기 버튼 추가, 이를 위해 백엔드 조회 기간 한도를 62일에서 121일로 늘리고 테스트 추가
- 문서: [화면 요건서(SCR)](frontend/docs/screen-requirements.md), [API 명세](frontend/docs/api-spec.md), [절감 시뮬레이션](frontend/docs/simulation/ess-saving-simulation.md), 발표 예상 질문

### 트러블슈팅 1. 평균 그래프와 피크 그래프를 한 축에 그리면 생기는 오해

- 문제
  - 피크 분석 화면을 추이 분석에 합치면서 일별 최대 피크를 전력 그래프에 함께 보여 줘야 했음
  - 한 그래프에 겹쳐 그리면 피크 선이 전력 그래프보다 위에 뜨거나, 반대로 더 낮게 보임
- 원인
  - 전력 그래프는 1시간 평균, 일별 최대 피크는 그날 15분 평균 중 최댓값으로 같은 kW지만 뜻이 다른 값
  - 짧게 튄 15분 피크는 1시간 평균에 묻혀 선이 위에 뜨고, 15분이 다 차지 않은 시간은 오히려 낮음
  - 일별 최대 피크 데이터에는 피크 시각이 없어 그 시각 칸에 찍을 수도 없음
- 해결
  - 그래프를 나눠 전력 그래프 아래에 일별 최대 피크 막대를 두고(높이 2 : 1), 날짜 칸과 좌우 여백을 맞춤
  - 막대가 어느 날인지 보이게 아래 그래프에도 같은 날짜 글자와 경계선을 표시
- 배운 점: 단위가 같아도 집계 방식이 다르면 같은 축에 그리지 않음

### 트러블슈팅 2. 시간표 ESS와 공정하게 비교하기

- 문제
  - 1년 시뮬레이션에서 흔한 시간표 ESS와 비교했더니, 시간표 ESS가 ESS를 아예 안 쓸 때보다 요금이 1,939만 원 더 나옴
  - 이대로면 WATTever의 절감 효과가 실제보다 크게 보임
- 원인
  - 시간표 ESS는 22시 경부하가 시작되자마자 최대 출력 500 kW로 한꺼번에 충전
  - 충전 전력이 공장 부하에 더해져 밤마다 새 피크(2,383 kW)가 생기고 기본요금이 2,860만 원 늘어남
- 해결
  - 충전은 경부하 동안, 방전은 최대부하 동안 고르게 나누는 시간표를 따로 만들어 공정한 비교 대상으로 둠
  - 백엔드 판단 엔진 코드를 그대로 불러 1년을 계산하고, 목표 피크 1,500~2,000 kW 11가지로 비교
  - 모든 목표에서 WATTever가 가장 쌌고, 목표 1,800 kW에서 고르게 나눈 시간표보다 연 381만 원 적음
  - 목표를 1,750 kW 이하로 낮추면 최고 피크가 오히려 올라가고 절감이 줄어드는 것도 확인해, 이 공장의 적정 목표가 1,800 kW 이상이라는 근거로 씀
  - 백엔드가 예측 오차를 24시간 전체에 더해 방어선을 올리는 문제를 찾아 팀에 공유 (고치면 순 절감이 연 약 2,543만 원으로 늘어남)
- 배운 점: 비교 대상이 불리하면 숫자는 커져도 설득력이 없음. 무엇과 비교한 숫자인지 함께 적어야 함

## 10. 프로젝트 소개 영상

[![시연 영상](presentation/screenshots/demo_video_thumbnail.png)](https://www.youtube.com/watch?v=UBxUccKGEMU)

이미지를 클릭하면 YouTube 시연 영상으로 이동합니다.

## 11. 회고

- 잘한 점
  - 백엔드보다 먼저 가짜 백엔드로 화면을 만들고 응답 모양을 명세와 맞춰 두어, 실제 API 연결을 사흘 만에 끝냄
  - 시연용 시나리오를 따로 만들어 실제 서버 상태와 상관없이 같은 장면을 촬영
  - 용어표, 상태 표시(도형 + 글자), "계산은 백엔드, 화면은 표시만" 같은 화면 규칙을 문서로 남겨 여러 사람과 AI가 함께 고쳐도 화면이 어긋나지 않게 함
- 아쉬운 점
  - 기능정의서 71개 중 15개는 구현하지 못함
  - 공장 부하는 공개 데이터(UCI 철강 공장)를 환산한 값이고 태양광·ESS는 가상 설비라, 실제 공장에서는 검증하지 못함
  - 판단 엔진의 예측 오차 반영 문제를 발표 직전에 찾아 결과에 반영하지 못함
- 향후 계획
  - 운영 이력이 쌓이면 강화학습으로 충·방전 판단
  - MES와 연결해 생산량당 전력 분석
  - 배터리실 온·습도가 기준을 넘으면 출력 제한, 쉬는 설비 원격 차단

## 12. 관련 문서

| 문서 | 내용 |
|---|---|
| [presentation/2조_SFaaS.pdf](presentation/2조_SFaaS.pdf) | 최종 발표 자료 (43쪽) |
| [frontend/docs/screen-requirements.md](frontend/docs/screen-requirements.md) | 화면별 기능 요건서 (SCR) |
| [frontend/docs/api-spec.md](frontend/docs/api-spec.md) | API 명세 (실제 백엔드 기준) |
| [frontend/docs/ess-recommendation.md](frontend/docs/ess-recommendation.md) | ESS 추천 로직 설명 |
| [frontend/docs/simulation/ess-saving-simulation.md](frontend/docs/simulation/ess-saving-simulation.md) | 1년 전기요금 절감 시뮬레이션 |
| [frontend/docs/fake-backend-mode.md](frontend/docs/fake-backend-mode.md) | 가짜 백엔드 모드 사용법 |
| [docs/decisions.md](docs/decisions.md) | 팀 결정 사항, 데이터 흐름 |
| [WATTever_기능정의서.xlsx](WATTever_기능정의서.xlsx) | 기능정의서 |
| [AGENTS.md](AGENTS.md) | AI 협업 규칙 |

## 13. 팀 README 원본 (개발 초기)

> 아래는 개발 초기에 팀이 함께 쓴 README입니다. 화면 이름과 아키텍처 그림은 초기 기획 기준이고, 최종 구성은 위 [3. 시스템 아키텍처](#3-시스템-아키텍처)와 [5. 화면](#5-화면)에 있습니다.

공장에 **한전 전기 + 태양광 + ESS(배터리)** 를 함께 공급한다고 가정하고, ESS의 **충전 / 방전 / 대기**를 추천해 전기요금을 줄이는 **하이브리드 공장 전력관리 시스템** 팀 프로젝트입니다.

- **가장 중요한 목적은 15분 최대수요전력(피크) 방어**입니다. 비싼 요금 시간대의 ESS 활용은 차순위 옵션입니다.
- 한전 100% / 태양광 자가소비 / 태양광+ESS 추천 운영, 3가지 방식의 전기요금을 비교해 절감 추정액을 보여줍니다.
- 태양광과 ESS는 가상 설비이며, 데이터는 대부분 시뮬레이션입니다.

| 화면 | 내용 |
|---|---|
| 실시간 관제 | 실시간 지표, 15분 피크 게이지, ESS 추천, 공장 레이아웃 / 전력 흐름 |
| 운영 이력 | 추천 → 적용 여부 → 결과 로그 |
| 성적표 | 피크 방어 실적, 운영 방식별 전기요금 비교, 탄소 절감 추정 |
| 설정 | 목표 피크, 요금 시간대·단가, ESS 사양, 운영 모드 |

기획 내용은 [회의 내용 정리](WATTever_회의내용정리.md)를 참고하세요.

### 기술 스택

| 구분 | 기술 |
|---|---|
| Frontend | Vue 3 (JavaScript), Vite, Pinia, Vue Router, ECharts |
| Backend | Spring Boot 4.1, Java 17, Gradle, Spring Data JPA |
| Database | PostgreSQL (Supabase, 팀 공용) |
| API 문서 | Swagger (springdoc-openapi) |

### 아키텍처

![아키텍처](docs/architecture.png)

자세한 결정 사항과 데이터 흐름은 [결정 사항](docs/decisions.md)을 참고하세요.

### 빠른 시작

> 처음이라면 [개발 환경 세팅 가이드](docs/1-getting-started.md)부터 읽어주세요.

```bash
# 1. DB 접속 정보 넣기 (처음 한 번)
#    backend/.env.example 을 복사해서 backend/.env 로 만들고 값 채우기

# 2. 백엔드 실행 → http://localhost:8080
cd backend
./gradlew bootRun

# 3. 프론트엔드 실행 (새 터미널) → http://localhost:5173
cd frontend
npm install
npm run dev
```

- Swagger (API 문서): http://localhost:8080/swagger-ui.html

### 폴더 구조

```
.
├── backend/              # Spring Boot 서버
├── frontend/             # Vue 웹 화면
└── docs/                 # 팀 가이드 문서
```

### 가이드 문서

1. [개발 환경 세팅](docs/1-getting-started.md) - 설치, 실행, 자주 나는 오류
2. [백엔드 가이드](docs/2-backend-guide.md) - API 하나 만드는 전체 흐름
3. [프론트엔드 가이드](docs/3-frontend-guide.md) - 화면에서 API 호출하고 상태 관리하기
4. [협업 가이드](docs/4-collaboration-guide.md) - Git 브랜치, 커밋, PR 규칙

팀 결정 사항(확정/미정)은 [결정 사항](docs/decisions.md)에 정리되어 있습니다.
