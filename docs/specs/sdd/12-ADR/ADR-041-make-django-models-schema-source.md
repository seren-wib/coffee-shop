### ADR-041 테이블 정의 원본은 모델과 마이그레이션

- Status: Accepted, 2026-11-17 (커피샵 Lead 결정, 팀장 위임)

#### Context

이유: 유지보수성, 배포 때 `migrate` 한 번으로 끝남.

#### Decision

테이블 정의의 원본은 `backend/*/models.py`와 Django 마이그레이션이다. `backend/schema.sql`은 지우고, 필요하면 `sqlmigrate`로 뽑아 본다. 부분 유니크 인덱스(기본 배송지 하나, 성공 결제 하나)와 CHECK 제약은 모델 `Meta.constraints`로 둔다.

#### Alternatives

버린 것: `schema.sql`을 원본으로 두기(ORM과 이중 관리, 이미 두 곳이 서로 다름).

#### Consequences

기록 없음
