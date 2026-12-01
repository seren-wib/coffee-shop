## 1. 환경

```mermaid
flowchart LR
  user[브라우저] -->|HTTPS| cf[Cloudflare 프록시<br>Full strict]
  cf -->|HTTPS 443, Origin CA| nginx
  op[운영자 PC] -->|SSH 22| ec2
  gha[GitHub Actions deploy] -->|OIDC, SSM Run Command| ssm[AWS SSM]
  ssm -.->|에이전트가 나가는 443으로 받음| ec2
  subgraph ec2[EC2 t3.micro · 서울 · Ubuntu 24.04]
    nginx[nginx] -->|정적 파일| dist[frontend/dist]
    nginx -->|/api/ 유닉스 소켓| guni[gunicorn 워커 3<br>Django]
    guni --> db[(SQLite WAL<br>/srv/coffee-shop/data)]
    timer[backup timer 04:00] --> bk[(/var/backups/coffee-shop)]
  end
  guni -.->|결제 켰을 때만| toss[토스페이먼츠 API]
```

| 환경 | 주소 | 용도 | 배포 방법 |
| --- | --- | --- | --- |
| 개발 | `http://localhost:5173`(Vite) + `http://localhost:8000`(Django) | 구현, 수동 확인 | 각자 실행(README, NFR-27) |
| 테스트(자동) | GitHub Actions | PR마다 `backend`·`frontend` 검사 | `ci.yml`(STP 7절) |
| 운영 | `https://<도메인>` | 시연, 평가 | `main` 머지 뒤 `deploy.yml`이 SSM으로 `deploy/deploy.sh <태그>`(2절). (2026-11-27 변경. 이전에는 `deploy/deploy.sh <태그>`를 운영자가 실행) |

- 스테이징은 없다(SDD 11.1). 운영에 올리기 전 확인은 자동 테스트와 개발 PC의 `npm run build` + `vite preview`다.
- 서버 안 폴더 배치, nginx 설정, 재시작·백업·감시는 SDD 11.2 ~ 11.5절, 환경 변수 이름은 SDD 10절이다.
- 결제: 운영 `.env`에 `TOSS_SECRET_KEY`가 비어 있으면 결제를 끈다. 결제 시작·확인·관리자 취소 승인이 503 `PAYMENTS_DISABLED`이고, 나머지(조회, 장바구니, 주문, 관리자 상태 변경)는 돈다(SDD 4.6.5). 이 프로젝트 전용 토스 테스트 키가 생기면 3.4절대로 켠다. 운영은 2026-12-01에 테스트 키로 켰다(3.4절). (2026-12-01 추가)
