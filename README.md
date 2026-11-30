<!-- Header -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,100:2563eb&height=200&section=header&text=Park%20Beom%20Hoon&fontSize=44&fontColor=ffffff&fontAlignY=36&desc=Backend%20Developer%20%C2%B7%20Java%20%2F%20Spring&descAlignY=58&descSize=18" />
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Noto+Sans+KR&weight=600&size=20&pause=1200&color=2563EB&center=true&vCenter=true&width=620&lines=%EB%8F%99%EC%8B%9C%EC%84%B1%EA%B3%BC+%EB%8D%B0%EC%9D%B4%ED%84%B0+%EC%A0%95%ED%95%A9%EC%84%B1%EC%9D%84+%EA%B3%A0%EB%AF%BC%ED%95%98%EB%8A%94+%EB%B0%B1%EC%97%94%EB%93%9C+%EA%B0%9C%EB%B0%9C%EC%9E%90;MSA+%C2%B7+Event-Driven+%C2%B7+Transactional+Outbox;%EB%B0%B0%EB%8B%AC+%EB%8F%84%EB%A9%94%EC%9D%B8+%EC%84%9C%EB%B2%84%EB%B6%80%ED%84%B0+%EC%A7%80%EB%8F%84+UI%EA%B9%8C%EC%A7%80+End-to-End" />
</p>

<p align="center">
  <a href="https://github.com/Beomul"><img src="https://img.shields.io/badge/GitHub-Beomul-181717?style=flat-square&logo=github" /></a>
  <img src="https://img.shields.io/badge/Java-21-007396?style=flat-square&logo=openjdk&logoColor=white" />
  <img src="https://img.shields.io/badge/Spring%20Boot-4.0-6DB33F?style=flat-square&logo=springboot&logoColor=white" />
  <img src="https://img.shields.io/badge/Open%20to-Work-22c55e?style=flat-square" />
</p>

---

## 👋 About Me

> **"동시에 100명이 눌러도 1명만 성공해야 하는 버튼"** 을 만드는 걸 좋아합니다.

- 🛵 **배달싹 (MSA 배달 플랫폼)** — `delivery` 서비스 **오너**. 배차 · 실시간 위치 추적 · 이벤트 발행 · 메일 알림을 설계부터 운영 배포까지 담당
- 🏕️ **BaseCamp (캠핑장 예약 플랫폼)** — 커뮤니티 **게시판 · 댓글 · 신고 · 이미지 업로드** 도메인 담당
- 🔁 서버만 만들고 끝내지 않고, 제가 만든 API를 쓰는 **라이더 화면(React)까지 직접 연결**해 End-to-End로 검증합니다
- 📝 커밋 하나에 의도 하나 — 이슈 번호 기반 Conventional Commits, PR 단위 리뷰

<br/>

## 🛠 Tech Stack

<p>
  <img src="https://skillicons.dev/icons?i=java,spring,postgres,mysql,redis,rabbitmq&theme=dark" /><br/>
  <img src="https://skillicons.dev/icons?i=docker,kubernetes,aws,terraform,githubactions,grafana&theme=dark" /><br/>
  <img src="https://skillicons.dev/icons?i=react,ts,tailwind,vite&theme=dark" />
</p>

| 분야 | 주력 | 경험 |
|---|---|---|
| **Backend** | Java 21, Spring Boot 4 / 3, Spring Data JPA, Flyway | Spring Security + JWT, OpenTelemetry |
| **Data / Messaging** | PostgreSQL, MySQL, Redis(Valkey) | RabbitMQ, Transactional Outbox, MinIO(S3) |
| **Infra / DevOps** | Docker, GitHub Actions | AWS EKS · SES · RDS, Helm, Argo CD, Terraform |
| **Frontend** | React 19, TypeScript, TanStack Query | Zustand, Tailwind CSS v4, Kakao Map SDK |

<br/>

## 🚀 Featured Projects

### 🛵 배달싹 — MSA 기반 배달 주문 플랫폼
<sub>2026.10 – 2026.11 · 5인 팀 · 6개 마이크로서비스 (gateway · member · store · order · payment · **delivery**) · 🔗 <a href="https://github.com/Beomul/SeSac-4">Repository</a></sub>

<p>
  <img src="https://img.shields.io/badge/Spring%20Boot%204-6DB33F?style=flat-square&logo=springboot&logoColor=white" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white" />
  <img src="https://img.shields.io/badge/Valkey%20(Redis)-DC382D?style=flat-square&logo=redis&logoColor=white" />
  <img src="https://img.shields.io/badge/AWS%20EKS%20%C2%B7%20SES-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white" />
  <img src="https://img.shields.io/badge/Kakao%20Map%20%2F%20Mobility-FFCD00?style=flat-square&logo=kakao&logoColor=black" />
  <img src="https://img.shields.io/badge/React%2019-61DAFB?style=flat-square&logo=react&logoColor=black" />
</p>

**🙋 My Role — Delivery 서비스 단독 담당 (Backend + Rider Frontend)**

```mermaid
flowchart LR
    O[order-service] -- OrderAccepted --> MQ[(RabbitMQ)]
    MQ -- consume<br/>멱등 처리 --> D

    subgraph D[delivery-service]
      direction TB
      C[배달 생성] --> A[배차 수락<br/>조건부 UPDATE]
      A --> P[픽업] --> F[배달 완료]
      A & P & F -. 같은 트랜잭션 .-> OB[(Outbox)]
    end

    OB -- OutboxPublisher --> MQ2[(RabbitMQ)]
    D -- 위치 · 경로 캐시 --> R[(Valkey)]
    D -- 지오코딩 · 길찾기 --> K[Kakao API]
    D -- 배차/픽업/완료 메일 --> S[AWS SES]
    R -- 폴링 --> UI[라이더 · 고객 지도 UI]
```

| 구현 기능 | 핵심 기술 포인트 |
|---|---|
| **배달 생성** | 주문 수락 이벤트(`OrderAccepted`)로만 생성 — HTTP 생성 API 제거로 서비스 간 결합 ↓, `ProcessedEvent` 로 **중복 소비 방지(멱등성)** |
| **배차 수락** | **조건부 UPDATE + 부분 유니크 인덱스**로 동시 수락 시 1명만 성공 (409), 라이더당 진행 중 배달 1건 보장 |
| **이벤트 발행** | **Transactional Outbox** — 상태 변경과 이벤트 저장을 한 트랜잭션에, 배정됐는데 이벤트가 유실되는 상황 차단 |
| **실시간 위치 추적** | Valkey(Redis)에 라이더 위치 저장 + TTL, **가상 GPS 시뮬레이터**(운송수단별 속도), 카카오 길찾기 경로 따라 이동 |
| **지도 UI** | 배차 전 → 가게까지 → 배달지까지 경로 전환, 남은 거리 · 예상 시간 표시 (React + Kakao Map) |
| **메일 알림** | 배차 · 픽업 · 완료 시 **AWS SES** 발송, `MailLog` 로 발송 이력/영구 실패 구분 |
| **라이더 화면** | 배차 대기(빠른 배달순 · 배달비순 정렬), 진행 중 배달, 배달 내역 캘린더 · 차트 |

<details>
<summary><b>🔥 Trouble Shooting — 동시 배차 수락 시 한 라이더가 2건을 잡는 문제</b></summary>
<br/>

**문제**  
"라이더는 진행 중 배달을 1건만" 규칙을 `SELECT → 검사 → UPDATE` 로 구현했더니, 같은 라이더가 **두 배달을 거의 동시에 수락하면 둘 다 SELECT 를 통과**해 2건이 배정됨.

**고민**
- 비관적 락(`SELECT ... FOR UPDATE`) → 대기 목록 전체에 잠금 경합, 처리량 저하
- 분산 락(Redis) → 인프라 의존 추가, 락 해제 실패 시 장애 지점 증가

**해결**
1. 배차는 `UPDATE ... WHERE id = ? AND status = 'WAITING'` **조건부 UPDATE** — 영향 행이 0이면 다른 라이더가 선점한 것으로 판단 → `409 DELIVERY_ALREADY_ASSIGNED`
2. DB에 `(rider_id) WHERE status IN (진행 중)` **부분 유니크 인덱스** 추가 (Flyway `V3`) → 애플리케이션 검사를 통과해도 **DB가 최종 보장**
3. 외부 HTTP 호출(member 서비스)은 **트랜잭션 밖으로** 분리 → 네트워크 대기 동안 커넥션 · 행 잠금을 잡지 않음

**결과**: 비관적 · 분산 락 없이 동시 요청에서도 "배달 1건 = 라이더 1명", "라이더 1명 = 진행 중 1건" 정합성 보장
</details>

<details>
<summary><b>🔥 Trouble Shooting — 상태는 바뀌었는데 이벤트가 사라지는 문제</b></summary>
<br/>

**문제**  
배차 완료 후 메시지 브로커 발행이 실패하면, DB는 `ASSIGNED` 인데 주문 서비스는 모르는 **데이터 불일치** 발생 가능.

**해결**  
배달 UPDATE 와 `Outbox` INSERT 를 **하나의 트랜잭션**으로 묶고, 별도 `OutboxPublisher` 가 RabbitMQ로 발행. 소비 측은 `ProcessedEvent` 테이블로 **at-least-once + 멱등 처리**.
</details>

<details>
<summary><b>🔥 Trouble Shooting — 운영 환경에서만 delivery 가 안 뜨는 문제</b></summary>
<br/>

- 삭제된 마이그레이션 이력 때문에 Flyway 검증 실패 → `ignore-migration-patterns: "*:missing"` 로 기동 보장
- 운영 이미지에서 위치 난수 생성기 초기화 실패 → 원인 수정 후 EKS 재배포
- Redis 장애 시 요청마다 예외 로그 폭주 → 장애 감지 시 **30초간 위치 기능만 차단 후 자동 복구**(서킷 브레이커 방식), 핵심 기능(배차 · 픽업 · 완료)은 계속 동작
</details>

---

### 🏕️ BaseCamp — 캠핑장 예약 플랫폼
<sub>2026.07 · 4인 팀 · 🔗 <a href="https://github.com/Beomul/team-basecamp">Repository</a></sub>

<p>
  <img src="https://img.shields.io/badge/Spring%20Boot%203.3-6DB33F?style=flat-square&logo=springboot&logoColor=white" />
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" />
  <img src="https://img.shields.io/badge/MinIO%20(S3)-C72E49?style=flat-square&logo=minio&logoColor=white" />
  <img src="https://img.shields.io/badge/Spring%20Security%20%2B%20JWT-6DB33F?style=flat-square&logo=springsecurity&logoColor=white" />
  <img src="https://img.shields.io/badge/React%2019-61DAFB?style=flat-square&logo=react&logoColor=black" />
</p>

**🙋 My Role — 커뮤니티(게시판 · 댓글) 도메인 Full-Stack**

| 구현 기능 | 핵심 기술 포인트 |
|---|---|
| **게시판 CRUD** | 작성 · 수정 · 삭제 · 단건/목록 조회 API + React 화면 연동 |
| **이미지 첨부** | MinIO(S3 호환) 업로드, 게시글 수정 · 삭제 시 **스토리지 객체까지 정리**해 고아 파일 방지 |
| **조회수** | JPQL 벌크 `UPDATE ... SET viewCount = viewCount + 1` 로 **원자적 증가** (Lost Update 방지) |
| **댓글** | 작성 · 목록 · 수정 · 삭제, 정렬 버그 수정 |
| **신고** | 게시글 신고 기능 |
| **마이페이지** | 내가 쓴 게시글 목록 |

---

## 📊 GitHub Stats

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=Beomul&show_icons=true&theme=tokyonight&hide_border=true&include_all_commits=true&count_private=true" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Beomul&layout=compact&theme=tokyonight&hide_border=true&langs_count=6" />
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=Beomul&theme=tokyonight&hide_border=true" />
</p>

---

## 📫 Contact

<p>
  <a href="https://github.com/Beomul"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" /></a>
  <!-- 연락처를 넣으려면 아래 주석을 풀고 이메일/블로그 주소를 채우세요 -->
  <!-- <a href="mailto:YOUR_EMAIL"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" /></a> -->
  <!-- <a href="https://YOUR_BLOG"><img src="https://img.shields.io/badge/Blog-20C997?style=for-the-badge&logo=velog&logoColor=white" /></a> -->
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:2563eb,100:0f172a&height=100&section=footer" />
</p>
