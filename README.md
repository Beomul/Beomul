<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,100:2563eb&height=200&section=header&text=Park%20Beom%20Hoon&fontSize=44&fontColor=ffffff&fontAlignY=36&desc=Backend%20Developer%20%C2%B7%20Java%20%2F%20Spring&descAlignY=58&descSize=18" />
</p>

<p align="center">
  Java / Spring 백엔드 개발자입니다.<br/>
  동시성 문제와 서비스 간 데이터 정합성에 관심이 많습니다.
</p>

<br/>

## Tech Stack

| 분류 | 기술 |
|---|---|
| **Language** | <img src="https://img.shields.io/badge/Java-007396?style=for-the-badge&logo=openjdk&logoColor=white" /> <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" /> |
| **Backend** | <img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white" /> <img src="https://img.shields.io/badge/Spring%20Security-6DB33F?style=for-the-badge&logo=springsecurity&logoColor=white" /> <img src="https://img.shields.io/badge/JPA-59666C?style=for-the-badge&logo=hibernate&logoColor=white" /> <img src="https://img.shields.io/badge/Flyway-CC0200?style=for-the-badge&logo=flyway&logoColor=white" /> |
| **Frontend** | <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" /> <img src="https://img.shields.io/badge/TanStack%20Query-FF4154?style=for-the-badge&logo=reactquery&logoColor=white" /> <img src="https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" /> <img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" /> |
| **Database** | <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" /> <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" /> |
| **Cache · MQ** | <img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white" /> <img src="https://img.shields.io/badge/RabbitMQ-FF6600?style=for-the-badge&logo=rabbitmq&logoColor=white" /> |
| **Infra · CI/CD** | <img src="https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white" /> <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" /> <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white" /> <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" /> <img src="https://img.shields.io/badge/Argo%20CD-EF7B4D?style=for-the-badge&logo=argo&logoColor=white" /> |
| **Storage** | <img src="https://img.shields.io/badge/MinIO-C72E49?style=for-the-badge&logo=minio&logoColor=white" /> <img src="https://img.shields.io/badge/Amazon%20S3-569A31?style=for-the-badge&logo=amazons3&logoColor=white" /> |
| **Monitoring** | <img src="https://img.shields.io/badge/OpenTelemetry-000000?style=for-the-badge&logo=opentelemetry&logoColor=white" /> <img src="https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white" /> |
| **Collaboration** | <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" /> <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" /> <img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" /> |

<br/>

## Projects

### 배달싹 — MSA 기반 배달 주문 플랫폼

| 기간 | 인원 | 담당 | 레포 |
|:---:|:---:|:---:|:---:|
| 2026.10 – 2026.11 | 5인 | delivery 서비스 (백엔드 + 라이더 화면) | [SeSac-4](https://github.com/Beomul/SeSac-4) |

<img src="https://img.shields.io/badge/Spring%20Boot%204-6DB33F?style=flat-square&logo=springboot&logoColor=white" /> <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" /> <img src="https://img.shields.io/badge/RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white" /> <img src="https://img.shields.io/badge/Valkey-DC382D?style=flat-square&logo=redis&logoColor=white" /> <img src="https://img.shields.io/badge/AWS%20EKS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white" /> <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" />

| 구분 | 내용 |
|---|---|
| **동시성 제어** | 동시 배차 수락 시 1명만 성공 (조건부 UPDATE + 부분 유니크 인덱스) |
| **이벤트 정합성** | Transactional Outbox로 이벤트 유실 방지, 소비 측 멱등 처리 |
| **실시간 위치** | Redis 기반 라이더 위치 추적, 카카오 길찾기 경로 연동 |
| **메일 알림** | 배차 · 픽업 · 완료 시 AWS SES 메일 발송 |
| **라이더 화면** | 배차 대기, 진행 중 배달, 배달 내역 화면 |

<br/>

### BaseCamp — 캠핑장 예약 플랫폼

| 기간 | 인원 | 담당 | 레포 |
|:---:|:---:|:---:|:---:|
| 2026.07 | 4인 | 커뮤니티 (백엔드 + 화면) | [team-basecamp](https://github.com/Beomul/team-basecamp) |

<img src="https://img.shields.io/badge/Spring%20Boot%203-6DB33F?style=flat-square&logo=springboot&logoColor=white" /> <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" /> <img src="https://img.shields.io/badge/MinIO-C72E49?style=flat-square&logo=minio&logoColor=white" /> <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" />

| 구분 | 내용 |
|---|---|
| **게시판 · 댓글** | 게시판 · 댓글 CRUD, 게시글 신고 |
| **이미지 업로드** | MinIO 업로드, 수정 · 삭제 시 저장된 파일까지 정리 |
| **조회수** | 벌크 UPDATE로 원자적 증가 |
| **마이페이지** | 내가 쓴 글 목록 |

<br/>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:2563eb,100:0f172a&height=100&section=footer" />
</p>
