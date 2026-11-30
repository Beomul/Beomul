## Park Beom Hoon

Java / Spring 백엔드 개발자입니다.
동시성 문제와 서비스 간 데이터 정합성에 관심이 많습니다.

<br/>

### Stack

![Java](https://img.shields.io/badge/Java-007396?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![JPA](https://img.shields.io/badge/JPA-59666C?style=flat-square&logo=hibernate&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)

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
