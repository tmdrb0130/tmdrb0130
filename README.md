# 이승규 | Backend & AI Developer

**문제의 본질을 파악하고, 더 나은 해결책을 고민하는 개발자**

Python과 Java를 중심으로 백엔드 개발과 AI 서비스 개발 경험을 쌓아 왔습니다.
실제 사용자를 위한 AI 서비스를 1인 개발·운영하며 요구사항 분석부터 설계, 구현, 배포, 성능 개선까지 경험했습니다.
기능 구현에 그치지 않고 요구사항과 운영 환경에 적합한 기술과 구조를 고민하며, 부족한 지식은 직접 학습하고 동료와 나누고자 합니다.

**Contact** · [Email](mailto:dltmdrb310@naver.com)

## Projects

### 01. [모창봇 (MOCHANG-BOT)](https://github.com/tmdrb0130/mochang-bot)
**로컬 LLM · RAG 기반 창업 신청서 작성 지원 서비스**  
`2026.08.31 – 2026.09.17` · 1인 개발 및 운영

- 창업 아이디어의 외부 전송을 줄이기 위해 로컬 LLM을 활용하고, RAG 기반 자료 조사·신청서 생성 파이프라인 구축
- FastAPI 비동기 작업 큐·워커, 문항별 병렬 생성, vLLM 우선순위 스케줄링 및 동시성 제어 구현
- Kubernetes(k3s) 기반 GPU 추론 환경 구축, 부하 테스트와 로그 분석을 통한 병목 개선
- JSON 벡터 저장소를 Chroma로 전환하고 기존 임베딩 19,681개 청크 이관

| 주요 성과 | 개선 결과 |
| :--- | :--- |
| 서비스 활용 | 지원자 743명 규모 사업에서 **신청서 초안 492건 생성** |
| 40명 동시 사용자 부하 테스트 인테이크 성공률 | 5% → **100%** |
| 사용자별 전체 처리시간 중앙값 | 27분 49초 → **10분 53초 (약 61% 단축)** |
| 벡터 저장소 초기 로딩시간 | 143.1초 → **3.0초** |

`Python` `FastAPI` `React` `vLLM` `LlamaIndex` `Chroma` `Kubernetes(k3s)`

### 02. [텔레오퍼레이션 · 강화학습 그리퍼 제어 시스템](https://github.com/devLkb/KDT_1_AX_rtauto)
**정밀 조립 공정 AX 전환을 위한 지역기업 연계 로봇 제어 프로젝트**  
`2026.06.24 – 2026.07.24` · 5인 팀 프로젝트 · (주)알티자동화 연계

- MediaPipe 기반 DG5F 실시간 원격 제어, 디지털 트윈, 관절 리타게팅 및 CCD IK 직접 구현·개선
- 작업공간 분석과 입력 로그 재생 A/B 테스트를 통한 제어 오차 및 떨림 개선
- AI·강화학습 스터디 주도 및 PPO 정책·보상 구조 공동 설계

| 주요 성과 | 개선 결과 |
| :--- | :--- |
| IK 목표점 작업공간 이탈률 | 89% → **10%** |
| 평균 손끝 오차 | 5.16cm → **1.33cm** |
| 손끝 고주파 속도 | 31.9cm/s → **3.3cm/s** |

`Python` `C#` `Unity` `MediaPipe` `OpenCV` `ML-Agents`

### 03. [LAND-IN](https://github.com/KDT-3Team-BlockchainTest/land-in)
**블록체인 기반 방문 인증 및 리워드 서비스**  
`2026.05` · 4인 팀 프로젝트 · 백엔드 및 블록체인 연동 담당

- Spring Boot 기반 NFC 방문 인증, Polygon NFT 발행, Hyperledger Fabric 방문 기록 및 포인트 지급 흐름 구현
- 포인트 적립·사용 및 QR 결제 처리 등 핵심 비즈니스 로직 구현
- 블록체인 원장과 서비스 DB 연동 및 모바일·웹 기능 연동

`Java` `Spring Boot` `MySQL` `Polygon` `Hyperledger Fabric` `React` `React Native`

## Tech Stack

| 분야 | 기술 |
| :--- | :--- |
| Language | **Python, Java**, C#, JavaScript, SQL, Solidity |
| Backend | FastAPI, Spring Boot, REST API, 비동기 작업 큐·워커 |
| Database | MySQL, Chroma |
| AI / ML | vLLM, LlamaIndex, PyTorch, MediaPipe, OpenCV, ML-Agents |
| Infrastructure | Docker, Kubernetes(k3s), Linux, Nginx |
| Frontend | React, Next.js, React Native |
| Collaboration | Git, GitHub, Notion, Figma |

## Experience & Education

| 기간 | 경력 및 활동 |
| :--- | :--- |
| 2026.09 – 2026.10 | 백석대학교 산학협력단 창업지원단 · AI 전담관리 계약직 |
| 2025.12 – 2026.07 | K-Digital Training · 지능형 블록체인 웹 개발자 양성과정 4기 수료 |
| 2025.06 – 2025.07 | 미래내일 일경험 프로젝트형 · 기업 연계 3D Digital Showroom 개발 |
| 2020.03 – 2026.08 | 백석대학교 컴퓨터공학부 멀티미디어학 전공 졸업 · 4.23 / 4.5 |

## Awards & Activities

- 보건복지부 국민행복 서비스 발굴·창업경진대회 입상 (2026)
- 중소벤처기업부 「모두의 창업」 2기 1라운드 진출 (2026)
- 미래내일 일경험 우수사례 공모전 청년 프로젝트 부문 장려상 (2025)
- 백석대학교 미래내일 일경험 프로젝트 성과 공유회 우수상 (2025)
