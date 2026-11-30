# 정은서 · AI 서비스 기획자

사용자 문제를 데이터로 정의하고, AI가 맡을 역할을 설계한 뒤 프로토타입으로 검증하는 서비스 기획자입니다.
요구사항 정의와 화면 설계부터 Figma 프로토타입, 사용자 검증까지 직접 맡아 왔습니다.

[웹 포트폴리오](https://engmusae.github.io/portfolio/) · [PDF](https://engmusae.github.io/portfolio/jeong-eunseo-portfolio.pdf)

## 주요 성과

- 한국교육공학회·한국교육정보미디어학회 추계공동학술대회 우수 포스터 발표상 **최우수상** (2025, CoAware)
- 알고리즘랩스 인턴 6개월간 현대모비스·기아 등 기업 AI 교육 과정 **10개 이상** 기획·운영
- SK이노베이션 인턴 중 Claude API 자동화로 리더십 가이드 **102건** 생성
- HY-LMS 개선 기획에서 요구사항 **30개**, 화면 **68개**, DB 테이블 **39개**를 추적표로 연결
- 한양대학교 졸업 평점 **4.28 / 4.5** (Summa Cum Laude)

## 만든 AI 서비스

LLM과 Agent를 활용해 만든 서비스입니다. SSAFY 과정 프로젝트와 개인 사이드 프로젝트가 함께 있습니다.

| 프로젝트 | 내용 | 기술 |
|---|---|---|
| [**맛집 플래너 (Agent)**](https://github.com/engmusae/restaurant-planner) | 출발지·도착 기한·이동 시간·택시비 조건에 맞는 식당만 근거와 함께 추천. 후보가 없으면 조건을 바꿔 최대 3회 재계획하고, 고른 식당을 식사 계획으로 저장·관리 | LangGraph, FastAPI, LLM, 카카오·기상청 API |
| [**산리오 캐릭터 RAG 도감 챗봇**](https://github.com/engmusae/sanrio-character-rag) | 질문마다 위키백과 문서를 수집·선별해 벡터 DB에 색인하고, 근거 문서만으로 답하며 실제 인용한 출처를 링크로 표시. 소울메이트 매칭·사실 판정기 기능 | LangGraph, RAG, ChromaDB, Streamlit, LLM |
| [**캐릭터 픽 (투표 게임)**](https://github.com/engmusae/character-produce101) | 캐릭터 카드에 픽/패스 투표 후 결과 비율 공개, 랭킹·코멘트·취향 월드컵. 로그인 없이 세션 키 + DB 유니크 제약으로 중복 투표 방지, annotate 집계로 N+1 제거 | Django, SQLite, Vanilla JS, PWA |
| [**AI 도서 추천 · 표지 생성**](https://github.com/engmusae/ai-book-recommender) | 취향 기반 도서 추천, 표지 이미지 생성과 분석. Guardrail로 부적절한 요청 차단, 요청 유형 자동 분류 | Django, FastAPI, LLM, 이미지 생성 |
| [**댓글 증강 시스템**](https://github.com/engmusae/stock-comment-augmenter) | 토스증권 커뮤니티 댓글을 실시간 크롤링하고 LLM으로 정제·증강 | Django, Selenium, LLM |
| [**ThRead 인증 · 도서 CRUD**](https://github.com/engmusae/thread-django-auth) | 커스텀 User 모델 기반 회원가입·로그인·회원정보 수정과 도서 CRUD | Django |
| [**ThRead 반응형 메인 페이지**](https://github.com/engmusae/thread-responsive-web) | 섹션별 컴포넌트를 반응형으로 구현하고 하나의 메인 페이지로 결합 | HTML, CSS, Bootstrap |
| [**도서 데이터 수집 · TTS**](https://github.com/engmusae/aladin-book-tts) | 알라딘 Open API로 도서 데이터를 수집·가공하고 소개글을 음성으로 변환 | Python, requests, gTTS |
| [**도서 데이터 분석**](https://github.com/engmusae/aladin-book-data-analysis) | 알라딘 도서 JSON을 파싱해 출판사·카테고리별로 집계 | Python |

### 기술 스택

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Selenium](https://img.shields.io/badge/Selenium-43B02A?style=flat-square&logo=selenium&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=flat-square&logo=bootstrap&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![ChromaDB](https://img.shields.io/badge/ChromaDB-FF6446?style=flat-square&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

## 일하는 방식

**문제를 숫자로 정의합니다.** 설문, 인터뷰, 페르소나, 5Whys로 사용자 문제를 좁힙니다. HYLO에서는 재학생 설문에서 "알림은 보지만 참여하지 않는" 학생 74.4%를 찾아 기획의 출발점으로 삼았습니다.

**AI의 역할을 나눠서 설계합니다.** 커리어WON케어에서 AI는 상황 진단과 업무 정리를 맡고, 계산은 규칙 엔진이 맡으며, 거래 실행에는 고객 승인을 거치게 했습니다.

**검증한 뒤 전달합니다.** Figma 프로토타입과 검증 지표로 아이디어를 확인합니다. 알고리즘랩스에서는 현대모비스·기아 등 기업 AI 교육 과정 10개 이상을 기획·운영했습니다.

## 수상

| 연도 | 대회 | 결과 |
|---|---|---|
| 2026 | 우리은행 X SSAFY 아이디어 경진대회 (커리어WON케어) | 장려상 |
| 2025.11 | 한국교육공학회·한국교육정보미디어학회 추계공동학술대회 우수 포스터 발표상 (CoAware) | **최우수상** |
| 2023 | IC-PBL Championship | **최우수상** |
| 2023 | UMC 5기 아이디어톤 (썰매) | 우수상 |
| 2023 | Value Creating 프로젝트 | 장려상 |

## 서비스 기획 프로젝트

### 서비스 기획 · PM

| 프로젝트 | 기간 | 역할 | 한 일 | 결과 |
|---|---|---|---|---|
| HY-LMS 개선 기획 | 2023.03~06 | PM, 디자이너 | 요구사항·화면·DB 추적 설계, 아키텍처, AI 챗봇 기획 | 요구사항 30 · 화면 68 · DB 39 |
| OKR Partner 목표관리 플랫폼 기획 | 2023.06~09 | 팀장 | 현대자동차그룹 실무자 연계. 직원 리뷰를 크롤링해 R 상관분석, Orange3 회귀분석으로 원인을 찾고 플랫폼 기획 | 기업 만족도와 가장 관련이 큰 요인(커리어 향상) 도출 |
| Miracle Play MVP 개선 | 2023.09~12 | 팀원 | 리텐션 개선 방향, AS-IS/TO-BE 화면·DB 설계 | 개선안 화면·DB 설계 |
| 썰매(Survey Mate) | 2023.11~2024 | PM, 9인 팀 | 문제 정의부터 MVP 배포까지 진행 | **MVP 배포, 아이디어톤 우수상** |

### AI 서비스 기획

| 프로젝트 | 기간 | 역할 | 한 일 | 결과 |
|---|---|---|---|---|
| 알고리즘랩스 인턴 | 2024 상반기 | 인턴 | 기아 DT/AI 아카데미, 현대모비스, 현대자동차 제조솔루션본부, 전문건설공제조합, 코웨이 등 기업 AI·데이터 교육 과정 기획·운영 | **6개월간 10개 이상**, 현대자동차 과정 만족도 4.5/5.0 |
| SK이노베이션 인턴 | 2024 상반기 | 인턴 | 리더십 진단 데이터 전처리와 분석(t-test, 텍스트 마이닝), Claude API를 적용한 리더십 가이드 자동 생성, 개선 영역 인벤토리 개발 | **리더십 가이드 102건** |
| HYLO | 2025.03~06 | 3인 팀 | 설문 분석, 양면 플랫폼 프로토타입, AI 인터뷰 분석 기획 | 미참여 학생 74.4% 문제 정의 |
| 픽업 플레이 | 2025.04 | 3인 팀 | AI 맞춤 학습 콘텐츠를 결합한 모빌리티 서비스, 수익 모델 설계 | 제로원 창업 해커톤 출품 |
| CoAware | 2025 | 6인 공동 연구 | 회의 음성을 분석해 LLM이 개인 피드백을 만들고 교사가 검토하는 흐름 설계 | **학술대회 최우수상** |
| 커리어WON케어 | 2026 | 팀 | 고객 여정, AI 역할 분리, 검증 지표 설계 | **우리은행 X SSAFY 장려상** |

기획 과정과 실제 작업 화면은 [웹 포트폴리오](https://engmusae.github.io/portfolio/)에 정리했습니다.

## 학력 · 경력

- 한양대학교 교육공학과, 정보시스템학과(제2전공) 졸업 (2021.03~2026.02), 평점 4.28/4.5, Summa Cum Laude
- SSAFY 16기, Python 트랙 (2026)
- 비즈니스프로젝트학기제 NewBiz Lab, HYLO 기획 (2025.03~06)
- MCI The Entrepreneurial School 해외 수학, Algorithmic Thinking · Human–AI Collaboration (2025.02)
- SK이노베이션, 리더십 진단 분석·AI 가이드 제작 인턴 (2024 상반기)
- 알고리즘랩스, AI 서비스 교육 기획·운영 인턴 (2024 상반기)
- IT 연합 동아리 UMC 5기 PM, '썰매' MVP 배포 (2023~2024)

자격: SQL 개발자(SQLD), 데이터분석 준전문가(ADsP), Google Analytics(GAIQ), 전산회계 2급

## 역량

- 서비스 기획: 요구사항 정의·추적, IA·화면 설계, Figma 프로토타입, 설문·UT 설계, BMC·수익 모델, 경쟁 분석
- AI 서비스 기획: AI 기능·역할 정의, 노코드 AI(AI Canvas), 프롬프트 전략 설계, 검증 지표 설계
- 데이터: SQL, R, SPSS, Orange3, 웹 크롤링, 회귀·분류·추천 모델 평가

## 연락처

- Email: jes107444@gmail.com
- Portfolio: [engmusae.github.io/portfolio](https://engmusae.github.io/portfolio/)
