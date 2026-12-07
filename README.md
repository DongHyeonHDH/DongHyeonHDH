<div align="center">

# 안녕하세요, 백엔드 개발자 황동현입니다 👋

**기능을 연결하고, 문제의 원인을 코드로 좁히는 개발자**

Java · Spring 기반 API 개발과 Elasticsearch 검색 연동 경험이 있습니다.<br/>
기술 이름보다 **직접 바꾼 동작과 그 이유**로 저를 소개합니다.

<br/>

[![Email](https://img.shields.io/badge/Email-aaabbb4202@naver.com-03C75A?style=flat-square&logo=naver&logoColor=white)](mailto:aaabbb4202@naver.com)
[![GitHub](https://img.shields.io/badge/GitHub-DongHyeonHDH-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/DongHyeonHDH)

</div>

---

## 🛠 Tech Stack

**Main**

![Java](https://img.shields.io/badge/Java-007396?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Spring Data JPA](https://img.shields.io/badge/Spring_Data_JPA-6DB33F?style=flat-square&logo=spring&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=flat-square&logo=springsecurity&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white)
![Elasticsearch](https://img.shields.io/badge/Elasticsearch-005571?style=flat-square&logo=elasticsearch&logoColor=white)
![Logstash](https://img.shields.io/badge/Logstash-005571?style=flat-square&logo=logstash&logoColor=white)
![Kibana](https://img.shields.io/badge/Kibana-005571?style=flat-square&logo=kibana&logoColor=white)

**Familiar**

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Apache Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

---

## 🚀 Featured Projects

### 📦 [Asset-Box](https://github.com/Teabag-BE/Asset-Box) — 3D 에셋 의뢰·공유 서비스 &nbsp;·&nbsp; [🌐 서비스](https://assetbox.cloud/)

> `Java` `Spring Boot` `Spring Data JPA` `Spring Security` · 8인 팀 · **게시물(Post) 도메인 백엔드 담당**

TA·Unity·Unreal 교육생이 에셋을 의뢰하고 결과물을 공유하는 서비스입니다. 게시물 CRUD, 첨부 파일·태그 연동, 목록 페이지네이션을 구현했습니다.

| 구분 | 문제 | 내가 한 일 |
|---|---|---|
| 🔐 [설계 개선](https://github.com/Teabag-BE/Asset-Box/commit/1d91446fcbbb960a60dc283a8f92aca3b0838bba) | 작성자 ID를 클라이언트 요청 본문(`authorId`)으로 받음 | DTO에서 `authorId`를 제거하고 `@AuthenticationPrincipal`의 인증 사용자로 작성자를 결정 → 작성자 정보의 출처를 서버가 확인한 인증 정보로 일원화 |
| 🐛 [트러블슈팅](https://github.com/Teabag-BE/Asset-Box/commit/e09840b7dfbf3d0c790a66cfc59492a969f2f136) | 게시물 목록 응답에 첨부 파일 정보가 누락됨 | 파일 정보를 담아 **반환된 객체가 사용되지 않는** 원인을 찾아 `info = info.setfiles(fileList)`로 재할당 |
| 📄 [페이지네이션](https://github.com/Teabag-BE/Asset-Box/commit/1470f40abd1403fb319608f1d31ff3da78b43715) | 게시물 전체 목록을 한 번에 반환 | `Pageable` + `Slice`로 페이지 단위 조회, 응답에 `content·page·size·hasNext` 포함 |

<br/>

### 🔎 [바로그림](https://github.com/kkyh12180/Baro_test) — AI 생성 이미지·프롬프트 검색 서비스

> `Python` `Django` `MySQL` `Elasticsearch` `Logstash` `Kibana` · 3인 팀 · **바네컴퍼니 인턴 (2023.07 – 2023.12)** · 검색 기능 및 데이터 연동 담당

생성형 이미지에 익숙하지 않은 사용자가 프롬프트와 생성 조건으로 이미지를 찾도록 돕는 서비스입니다. Elasticsearch를 도입해 Django와 연결하고, Logstash로 MySQL 데이터를 Elasticsearch로 적재했습니다.

| 구분 | 문제 | 내가 한 일 |
|---|---|---|
| 🔢 [검색 조건 수정](https://github.com/kkyh12180/Baro_test/commit/0ce4ea806cb7af439d35d60123f9630229a2f470) | 수치형 값인 `cfg_scale`·`denoising_strength`를 문자열 구문 검색(`match_phrase`)으로 처리 | `range` 질의로 분리해 데이터 타입에 맞는 검색 쿼리를 구성 |
| 🧩 데이터 혼입 대응 | Logstash 작업 중 로그 데이터가 프롬프트 데이터로 섞여 들어감 | 파이프라인 실행이 겹칠 가능성을 검토하고 실행 간격을 1분 → 2분으로 조정, 당시 현상 해소 확인 |
| 📊 [트렌드 집계](https://github.com/kkyh12180/Baro_test/commit/398d60bd77159367e8e9cacc2535f59a1cead045) | 트렌드가 이미지 프롬프트 빈도만으로 집계됨 | 검색 로그를 포함하고, 대상별 빈도를 정규화해 합산하는 집계 로직 추가 |

> 💡 **배운 점** — 실행 간격 조정은 증상 완화였고, 이미지 작업이 실행되지 않으면 로그 작업도 멈추는 의존성 문제는 과제로 남았습니다. *임시 대응과 근본적인 구조 개선을 구분해서 판단하는 습관*을 얻었습니다.

<br/>

<details>
<summary><b>📁 그 밖의 프로젝트</b></summary>
<br/>

| 프로젝트 | 기술 | 내용 |
|---|---|---|
| [다중 채팅 프로그램](https://github.com/wooyebin/sysprgm_2team) | `C` `Linux` | 5인 팀 공동 아키텍트·개발자. 1:N 채팅, 자리비움, 공지사항 기능 (2021.11 – 12) |
| [오식이 — 음식 추천 앱](https://github.com/ehtjsv2/MoAppTeam4) | `Kotlin` `SQLite` | 음식·레시피 데이터 수집·전처리, 선호도·식사 기록 기반 추천 |
| 코로나 정보 조회 웹 | `MySQL` `PHP` | 환자 지역 정보 DB 구성, 정보 및 병원 위치 조회 |
| 유사 문서 검색 | `Python` `TF-IDF` | TF-IDF와 코사인 유사도로 검색어와 유사한 문서 5건 출력 |

</details>

---

## 📈 GitHub Stats

<div align="center">

<img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=DongHyeonHDH&theme=default" alt="GitHub Profile Details" width="90%" />

<img src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=DongHyeonHDH&theme=default" alt="GitHub Stats" width="45%" />
<img src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=DongHyeonHDH&theme=default" alt="Most Commit Language" width="45%" />

<img src="https://streak-stats.demolab.com?user=DongHyeonHDH&hide_border=true&theme=default&locale=ko" alt="GitHub Streak" width="90%" />

</div>

<div align="center">

<!-- ALGO-STATS:START -->

### 🧩 Algorithm Problem Solving

<img src="./assets/algo-card.svg" alt="Algorithm stats card" width="380" />

| 티어 | 문제 수 |
|---|---|
| D2 | 1 |
| D3 | 2 |
| D4 | 12 |
| D5 | 1 |
| D6 | 1 |

**사용 언어**: `java` 21

**자주 푼 유형 TOP 6**: `implementation` (16), `graph` (6), `bfs` (6), `dfs` (5), `union-find` (3), `dynamic-programming` (2)

<details>
<summary>최근 푼 문제 (8)</summary>

| 날짜 | 문제 | 플랫폼 | 티어 | 유형 |
|---|---|---|---|---|
| 2026-10-27 | [[4007] [Professional] 간담회 참석](https://app.notion.com/p/4007-Professional-40685b4179ee8173a2c8c0d0220de8b5) | SWEA | D4 | graph, dijkstra |
| 2026-10-27 | [[1238] [S/W 문제해결 기본] 10일차 - Contact](https://app.notion.com/p/1238-S-W-10-Contact-40685b4179ee81ce927ee124d4eea4a1) | SWEA | D4 | graph, bfs |
| 2026-10-15 | [[1949] [모의 SW 역량테스트] 등산로 조성](https://app.notion.com/p/1949-SW-3fa85b4179ee81e3b490e588ac2e90dc) | SWEA | - | dfs, implementation |
| 2026-10-14 | [[3307] 최장 증가 부분 수열](https://app.notion.com/p/3307-3f985b4179ee815a8b7aef8852888b2b) | SWEA | D3 | dynamic-programming, implementation |
| 2026-10-14 | [[2477] [모의 SW 역량테스트] 차량 정비소](https://app.notion.com/p/2477-SW-3f985b4179ee81869ff8d6d160e52395) | SWEA | - | implementation |
| 2026-10-13 | [[2115] [모의 SW 역량테스트] 벌꿀채취](https://app.notion.com/p/2115-SW-3f885b4179ee81efb2f5eade8d828b23) | SWEA | - | implementation |
| 2026-10-07 | [[1249] [S/W 문제해결 응용] 4일차 - 보급로](https://app.notion.com/p/1249-S-W-4-3f285b4179ee81029e6ac960af0f54d5) | SWEA | D4 | graph, implementation |
| 2026-10-06 | [[3124] 최소 스패닝 트리](https://app.notion.com/p/3124-3f185b4179ee819ca83cddcf04fb11c7) | SWEA | D4 | graph, greedy, union-find |

</details>

_Last synced: 2026-12-07 02:11 UTC · from [Algorithm Note](https://notion.so) via GitHub Actions_

<!-- ALGO-STATS:END -->

</div>

---

## 🎓 Education & Experience

| 기간 | 내용 |
|---|---|
| 2026.07 – | **SSAFY** |
| 2026.04 – 2026.07 | **가상융합기술 아카데미** 백엔드 전공 |
| 2025.01 – 2025.04 | **SK쉴더스 루키즈** |
| 2023.07 – 2023.12 | **바네컴퍼니 인턴** — 바로그림 프로젝트, Elasticsearch·Django 연동 |
| 2018.03 – 2024.02 | **경북대학교 컴퓨터학부** 글로벌SW융합전공 / 비즈니스인텔리전스 융합전공 졸업 |

## 📜 Certifications & Languages

- **정보처리기사** · **SQLD**
- **TOEIC** 715 (2026.05) · **JLPT** N3 (2020.12)

---

## 🙋 How I Work

- ⏰ **기한을 지키는 것**을 매우 중요하게 생각합니다.
- 🧭 문제가 생겨도 그 상황 안에서 **진행 가능한 최선의 방향**을 찾습니다.
- 🤝 맡은 역할과 팀의 목표를 함께 고려하며, 적극적으로 소통합니다.

<div align="center">
<br/>

*농구와 게임, 훌쩍 떠나는 여행을 좋아합니다* 🏀🎮✈️

</div>
