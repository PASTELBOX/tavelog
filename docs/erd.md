# 맛로그 ERD

API 명세([openapi.yaml](openapi.yaml))의 데이터를 어떤 테이블에 저장할지 정한 문서다. DB는 MySQL 8.4를 쓴다.

## 1. 한눈에 보기

| 모듈 | 테이블 | 저장하는 것 |
|---|---|---|
| 회원 | `users`, `refresh_tokens` | 회원과 로그인 연장용 토큰 |
| 맛집 | `restaurants` | 맛집 정보와 누적 예약 수 |
| 예약 | `time_slots`, `reservations` | 예약 시간대와 손님의 예약 |

```mermaid
erDiagram
    users ||--o{ refresh_tokens : "로그인"
    users ||--o{ restaurants : "등록"
    users ||--o{ reservations : "예약"
    restaurants ||--o{ time_slots : "시간대"
    time_slots ||--o{ reservations : "예약"
```

## 2. 내가 정할 것

코드를 쓰기 전에 정하고 `docs/decisions/`에 이유를 남긴다.

### ID를 어떤 형식으로 저장할까 → 정함

모든 테이블의 ID는 **UUID v7**로 만들고 DB에는 **`BINARY(16)`**으로 저장한다. API에서는 글자(UUID)로 주고받는다. 이유는 [0001](decisions/0001-id-format.md)에 남겼다.

- 검토한 후보: `CHAR(36)`, `BINARY(16)`, 자동 증가 숫자, 숫자 PK와 UUID 컬럼을 함께 두기 / UUID v4, v7

### 같은 손님의 중복 예약을 어떻게 막을까 → 정함

규칙은 "확정된 예약은 시간대마다 한 번, 취소한 뒤에는 다시 예약 가능"이다. DB가 `status`로 계산하는 `confirmed_flag`를 UNIQUE에 넣어 막는다. MySQL의 UNIQUE는 NULL이 있는 행을 중복으로 보지 않으므로, 취소한 예약은 검사에서 빠진다. 이유는 [0002](decisions/0002-duplicate-reservation.md)에 남겼다.

## 3. 공통 규칙

- 이름은 DB에서 `snake_case`, API에서 `camelCase`를 쓴다.
- 시각은 `DATETIME(3)`에 UTC로 저장하고, 화면에서 한국 시간으로 바꾼다. 취소 마감은 한국 날짜를 기준으로 계산한다.
- "NULL 가능"이라고 적지 않은 컬럼은 모두 `NOT NULL`이다.
- 관계가 있는 컬럼에는 외래 키를 건다. 서버와 DB가 하나이므로 없는 데이터를 가리키는 일을 DB가 막게 한다.

## 4. 테이블

### users

| 컬럼 | 타입 | 설명 |
|---|---|---|
| `id` | BINARY(16), PK | 회원 ID (UUID v7) |
| `email` | VARCHAR(254), UNIQUE | 로그인 이메일 → 409 `EMAIL_ALREADY_EXISTS` |
| `password_hash` | VARCHAR(255) | 비밀번호 해시. 원문은 저장하지 않는다 |
| `nickname` | VARCHAR(20) | 중복 가능 |
| `role` | ENUM | `CUSTOMER`, `OWNER`, `ADMIN` |
| `created_at` | DATETIME(3) | 가입 시각 |

### refresh_tokens

기기마다 로그인할 때 한 줄씩 생긴다. 로그아웃하면 그 기기의 토큰만 폐기한다.

| 컬럼 | 타입 | 설명 |
|---|---|---|
| `id` | BINARY(16), PK | 토큰 ID (UUID v7) |
| `user_id` | BINARY(16), FK → `users.id` | 회원. 회원을 지우면 함께 삭제 |
| `token_hash` | CHAR(64), UNIQUE | 토큰의 SHA-256 해시. DB가 유출돼도 바로 쓸 수 없게 한다 |
| `expires_at` | DATETIME(3) | 만료 시각 |
| `revoked_at` | DATETIME(3), NULL 가능 | 폐기 시각. 연장하거나 로그아웃하면 채운다 |
| `created_at` | DATETIME(3) | 발급 시각 |

### restaurants

| 컬럼 | 타입 | 설명 |
|---|---|---|
| `id` | BINARY(16), PK | 맛집 ID (UUID v7) |
| `owner_id` | BINARY(16), FK → `users.id` | 등록한 회원 |
| `name` | VARCHAR(50) | 이름 |
| `category` | ENUM | `FINE_DINING`, `OMAKASE`, `LOCAL` |
| `region` | ENUM | 17개 시·도 코드 (`SEOUL`, `BUSAN` 등). 전체 목록은 openapi.yaml의 `Region` |
| `address` | VARCHAR(200) | 주소 |
| `reservation_count` | INT, 기본 0 | 취소되지 않은 누적 예약 건수 (인기순) |
| `created_at` | DATETIME(3) | 등록 시각 |

- UNIQUE `(name, address)` → 409 `RESTAURANT_ALREADY_EXISTS`
- 정렬용 인덱스는 처음에 만들지 않는다. 느린 조회 실험에서 측정한 뒤 추가한다.

### time_slots

| 컬럼 | 타입 | 설명 |
|---|---|---|
| `id` | BINARY(16), PK | 시간대 ID (UUID v7) |
| `restaurant_id` | BINARY(16), FK → `restaurants.id` | 맛집 |
| `start_at` | DATETIME(3) | 시작 시각 |
| `capacity` | INT | 총 인원. CHECK 1~500 |
| `reserved_count` | INT, 기본 0 | 예약된 인원 |
| `created_at` | DATETIME(3) | 등록 시각 |

- UNIQUE `(restaurant_id, start_at)` → 409 `TIME_SLOT_ALREADY_EXISTS`
- CHECK `0 <= reserved_count AND reserved_count <= capacity`: 코드에 실수가 있어도 정원을 넘지 못한다.

### reservations

| 컬럼 | 타입 | 설명 |
|---|---|---|
| `id` | BINARY(16), PK | 예약 ID (UUID v7) |
| `time_slot_id` | BINARY(16), FK → `time_slots.id` | 시간대 |
| `customer_id` | BINARY(16), FK → `users.id` | 예약한 회원 |
| `party_size` | INT | 예약 인원. CHECK 1~20 |
| `status` | ENUM | `CONFIRMED`, `CANCELLED` |
| `confirmed_flag` | TINYINT, NULL 가능, 생성 컬럼 | DB가 계산한다. `CONFIRMED`면 1, 아니면 NULL |
| `created_at` | DATETIME(3) | 예약 시각 |
| `cancelled_at` | DATETIME(3), NULL 가능 | 취소 시각 |

- UNIQUE `(time_slot_id, customer_id, confirmed_flag)` → 409 `RESERVATION_ALREADY_EXISTS`

## 5. 이렇게 설계한 이유

### 예약된 인원을 시간대에 저장한다

예약을 매번 더해서 남은 자리를 구하면, 확인과 저장 사이에 다른 예약이 끼어들 수 있다. `reserved_count`가 있으면 확인과 차감을 한 문장으로 처리할 수 있다.

```sql
UPDATE time_slots
SET reserved_count = reserved_count + 4
WHERE id = ? AND reserved_count + 4 <= capacity;
```

바뀐 행이 없으면 자리가 부족한 것이다. 예약 저장과 한 트랜잭션으로 묶는다. 동시 예약 실험에서 비관적 락, 낙관적 락과 비교한다.

취소할 때는 상태가 `CONFIRMED`인 예약만 바꾸고, 실제로 한 행이 바뀌었을 때만 자리를 돌려준다. 취소 버튼을 두 번 눌러도 자리가 두 번 늘지 않는다.

### 계산할 수 있는 값은 저장하지 않는다

취소 마감(`cancelDeadline`)은 `start_at`으로, 남은 자리(`remainingCount`)는 `capacity - reserved_count`로 구한다.

### 누적 예약 수는 맛집에도 저장한다

인기순으로 정렬할 때마다 모든 예약을 세지 않기 위해서다. 예약이나 취소와 같은 트랜잭션에서 함께 바꾼다.
