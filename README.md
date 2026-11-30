<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,100:2563eb&height=200&section=header&text=Park%20Beom%20Hoon&fontSize=44&fontColor=ffffff&fontAlignY=36&desc=Backend%20Developer%20%C2%B7%20Java%20%2F%20Spring&descAlignY=58&descSize=18" />
</p>

Java / Spring 백엔드 개발자입니다.
동시성 문제와 서비스 간 데이터 정합성에 관심이 많습니다.

<br/>

### Stack

| 분류 | 기술 |
|---|---|
| **Language** | ![Java](https://img.shields.io/badge/Java-007396?style=flat-square&logo=openjdk&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) |
| **Backend** | ![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white) ![Spring Security](https://img.shields.io/badge/Spring%20Security-6DB33F?style=flat-square&logo=springsecurity&logoColor=white) ![JPA](https://img.shields.io/badge/JPA-59666C?style=flat-square&logo=hibernate&logoColor=white) ![Flyway](https://img.shields.io/badge/Flyway-CC0200?style=flat-square&logo=flyway&logoColor=white) |
| **Frontend** | ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![TanStack Query](https://img.shields.io/badge/TanStack%20Query-FF4154?style=flat-square&logo=reactquery&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white) ![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white) |
| **Database** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) |
| **Cache** | ![Redis](https://img.shields.io/badge/Redis%20%2F%20Valkey-DC382D?style=flat-square&logo=redis&logoColor=white) |
| **Messaging** | ![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white) |
| **Storage** | ![MinIO](https://img.shields.io/badge/MinIO-C72E49?style=flat-square&logo=minio&logoColor=white) ![Amazon S3](https://img.shields.io/badge/Amazon%20S3-569A31?style=flat-square&logo=amazons3&logoColor=white) |
| **Infra** | ![AWS](https://img.shields.io/badge/AWS%20EKS%20%C2%B7%20SES-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white) |
| **CI/CD** | ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![Argo CD](https://img.shields.io/badge/Argo%20CD-EF7B4D?style=flat-square&logo=argo&logoColor=white) |
| **Monitoring** | ![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-000000?style=flat-square&logo=opentelemetry&logoColor=white) ![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white) |
| **External API** | ![Kakao](https://img.shields.io/badge/Kakao%20Map%20%C2%B7%20Mobility-FFCD00?style=flat-square&logo=kakao&logoColor=black) |
| **Collaboration** | ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) ![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white) ![Discord](https://img.shields.io/badge/Discord-5865F2?style=flat-square&logo=discord&logoColor=white) |

<br/>

### Projects

**[배달싹](https://github.com/Beomul/SeSac-4)** — MSA 기반 배달 주문 플랫폼 · 2026.10 – 11 · 5인

`Spring Boot 4` `PostgreSQL` `RabbitMQ` `Valkey` `AWS EKS` `React`

delivery 서비스 담당 (백엔드 + 라이더 화면)

- 동시 배차 수락 시 1명만 성공하도록 조건부 UPDATE + 부분 유니크 인덱스로 처리
- Transactional Outbox로 상태 변경과 이벤트 발행의 정합성 보장, 소비 측 멱등 처리
- Redis 기반 라이더 실시간 위치 추적, 카카오 길찾기 경로 연동
- 배차 · 픽업 · 완료 시 AWS SES 메일 발송
- 라이더 배차 대기 / 진행 중 배달 / 배달 내역 화면 구현

<br/>

**[BaseCamp](https://github.com/Beomul/team-basecamp)** — 캠핑장 예약 플랫폼 · 2026.07 · 4인

`Spring Boot 3` `MySQL` `MinIO` `React`

커뮤니티 담당

- 게시판 · 댓글 CRUD, 게시글 신고
- MinIO 이미지 업로드, 게시글 수정 · 삭제 시 저장된 파일까지 정리
- 벌크 UPDATE로 조회수 원자적 증가

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:2563eb,100:0f172a&height=100&section=footer" />
</p>
