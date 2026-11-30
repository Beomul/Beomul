<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,100:2563eb&height=200&section=header&text=Park%20Beom%20Hoon&fontSize=44&fontColor=ffffff&fontAlignY=36&desc=Backend%20Developer%20%C2%B7%20Java%20%2F%20Spring&descAlignY=58&descSize=18" />
</p>

<p align="center">
  Java / Spring 백엔드 개발자입니다.<br/>
  동시성 문제와 서비스 간 데이터 정합성에 관심이 많습니다.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/MSA-0f172a?style=flat-square" />
  <img src="https://img.shields.io/badge/Event--Driven-1e3a8a?style=flat-square" />
  <img src="https://img.shields.io/badge/Transactional%20Outbox-1d4ed8?style=flat-square" />
  <img src="https://img.shields.io/badge/Concurrency-2563eb?style=flat-square" />
</p>

<br/>

## Tech Stack

<table>
  <tr>
    <td align="center" width="140"><b>Language</b></td>
    <td><img src="https://skillicons.dev/icons?i=java,ts&theme=dark" height="40" /></td>
  </tr>
  <tr>
    <td align="center"><b>Backend</b></td>
    <td>
      <img src="https://skillicons.dev/icons?i=spring&theme=dark" height="40" />
      &nbsp;<img src="https://img.shields.io/badge/Spring%20Security-6DB33F?style=flat-square&logo=springsecurity&logoColor=white" />
      <img src="https://img.shields.io/badge/JPA-59666C?style=flat-square&logo=hibernate&logoColor=white" />
      <img src="https://img.shields.io/badge/Flyway-CC0200?style=flat-square&logo=flyway&logoColor=white" />
    </td>
  </tr>
  <tr>
    <td align="center"><b>Frontend</b></td>
    <td>
      <img src="https://skillicons.dev/icons?i=react,tailwind,vite&theme=dark" height="40" />
      &nbsp;<img src="https://img.shields.io/badge/TanStack%20Query-FF4154?style=flat-square&logo=reactquery&logoColor=white" />
    </td>
  </tr>
  <tr>
    <td align="center"><b>Database</b></td>
    <td><img src="https://skillicons.dev/icons?i=postgres,mysql&theme=dark" height="40" /></td>
  </tr>
  <tr>
    <td align="center"><b>Cache · MQ</b></td>
    <td><img src="https://skillicons.dev/icons?i=redis,rabbitmq&theme=dark" height="40" /></td>
  </tr>
  <tr>
    <td align="center"><b>Infra · CI/CD</b></td>
    <td>
      <img src="https://skillicons.dev/icons?i=aws,docker,kubernetes,githubactions&theme=dark" height="40" />
      &nbsp;<img src="https://img.shields.io/badge/Argo%20CD-EF7B4D?style=flat-square&logo=argo&logoColor=white" />
      <img src="https://img.shields.io/badge/MinIO%20%2F%20S3-C72E49?style=flat-square&logo=minio&logoColor=white" />
    </td>
  </tr>
  <tr>
    <td align="center"><b>Monitoring</b></td>
    <td>
      <img src="https://skillicons.dev/icons?i=grafana&theme=dark" height="40" />
      &nbsp;<img src="https://img.shields.io/badge/OpenTelemetry-000000?style=flat-square&logo=opentelemetry&logoColor=white" />
    </td>
  </tr>
  <tr>
    <td align="center"><b>Collaboration</b></td>
    <td><img src="https://skillicons.dev/icons?i=git,github,discord&theme=dark" height="40" /></td>
  </tr>
</table>

<br/>

## Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Beomul/SeSac-4">배달싹</a></h3>
      <sub>MSA 기반 배달 주문 플랫폼 · 2026.10 – 11 · 5인</sub>
      <p>
        <img src="https://img.shields.io/badge/Spring%20Boot%204-6DB33F?style=flat-square&logo=springboot&logoColor=white" />
        <img src="https://img.shields.io/badge/RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white" />
        <img src="https://img.shields.io/badge/Valkey-DC382D?style=flat-square&logo=redis&logoColor=white" />
        <img src="https://img.shields.io/badge/AWS%20EKS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white" />
      </p>
      <b>delivery 서비스 담당</b> (백엔드 + 라이더 화면)
      <ul>
        <li>동시 배차 수락 시 1명만 성공 — 조건부 UPDATE + 부분 유니크 인덱스</li>
        <li>Transactional Outbox로 이벤트 발행 정합성 보장, 소비 측 멱등 처리</li>
        <li>Redis 기반 라이더 실시간 위치 추적 + 카카오 길찾기 경로</li>
        <li>배차 · 픽업 · 완료 AWS SES 메일 발송</li>
        <li>라이더 배차 대기 / 진행 중 / 배달 내역 화면</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Beomul/team-basecamp">BaseCamp</a></h3>
      <sub>캠핑장 예약 플랫폼 · 2026.07 · 4인</sub>
      <p>
        <img src="https://img.shields.io/badge/Spring%20Boot%203-6DB33F?style=flat-square&logo=springboot&logoColor=white" />
        <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" />
        <img src="https://img.shields.io/badge/MinIO-C72E49?style=flat-square&logo=minio&logoColor=white" />
        <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" />
      </p>
      <b>커뮤니티 담당</b> (백엔드 + 화면)
      <ul>
        <li>게시판 · 댓글 CRUD, 게시글 신고</li>
        <li>MinIO 이미지 업로드, 수정 · 삭제 시 저장 파일까지 정리</li>
        <li>벌크 UPDATE로 조회수 원자적 증가</li>
        <li>마이페이지 내가 쓴 글 목록</li>
      </ul>
    </td>
  </tr>
</table>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:2563eb,100:0f172a&height=100&section=footer" />
</p>
