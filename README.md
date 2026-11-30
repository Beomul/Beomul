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
| **Language** | Java, TypeScript |
| **Backend** | Spring Boot, Spring Security, Spring Data JPA, Flyway |
| **Frontend** | React, TanStack Query, Tailwind CSS, Vite |
| **Database** | PostgreSQL, MySQL |
| **Cache · MQ** | Redis (Valkey), RabbitMQ |
| **Infra · CI/CD** | AWS (EKS, SES), Docker, Kubernetes, GitHub Actions, Argo CD |
| **Storage** | MinIO, Amazon S3 |
| **Monitoring** | OpenTelemetry, Grafana |
| **Collaboration** | Git, GitHub, Discord |

<br/>

## Projects

### [배달싹](https://github.com/Beomul/SeSac-4)

MSA 기반 배달 주문 플랫폼 · 2026.10 – 2026.11 · 5인

`Spring Boot 4` `PostgreSQL` `RabbitMQ` `Valkey` `AWS EKS` `React`

**delivery 서비스 담당 (백엔드 + 라이더 화면)**

- 동시 배차 수락 시 1명만 성공하도록 조건부 UPDATE와 부분 유니크 인덱스로 처리
- Transactional Outbox로 이벤트 발행 정합성 보장, 소비 측 멱등 처리
- Redis 기반 라이더 실시간 위치 추적, 카카오 길찾기 경로 연동
- 배차 · 픽업 · 완료 시 AWS SES 메일 발송
- 라이더 배차 대기, 진행 중 배달, 배달 내역 화면 구현

<br/>

### [BaseCamp](https://github.com/Beomul/team-basecamp)

캠핑장 예약 플랫폼 · 2026.07 · 4인

`Spring Boot 3` `MySQL` `MinIO` `React`

**커뮤니티 담당 (백엔드 + 화면)**

- 게시판 · 댓글 CRUD, 게시글 신고
- MinIO 이미지 업로드, 게시글 수정 · 삭제 시 저장된 파일까지 정리
- 벌크 UPDATE로 조회수 원자적 증가
- 마이페이지 내가 쓴 글 목록

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:2563eb,100:0f172a&height=100&section=footer" />
</p>
