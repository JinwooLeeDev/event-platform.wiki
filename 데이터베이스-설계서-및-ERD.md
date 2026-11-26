[[Home]] · ← [[권한별 기능 매트릭스]] · [[사용자 시나리오 및 업무 규칙]] →

# Busan Play 데이터베이스 설계서 및 ERD

> 기준: `main` `6a8b0b2` (2026-11-24, 마지막 PR `#174`). 통합 테스트는 `987987b`(11-21) 기준
> 근거: `@Entity` 21개, `*Repository`의 잠금 쿼리, `*Service`의 트랜잭션 코드, `db/demo-data.sql`, `db/manual/event-translation.sql`
> 표기: **(앱)** = DB 기본값이 아니라 Java 코드(엔티티 생성자·필드 초기값)가 넣는 값

---

## 1. 문서 개요

### 1.1 목적

본 문서는 Busan Play(부산 문화행사·팝업·전시 플랫폼)에서 사용하는 테이블, 컬럼, 제약조건, 관계, 인덱스와 트랜잭션 범위를 정리합니다. 팀원들이 같은 데이터 구조와 상태 규칙을 기준으로 개발·테스트하고, 참가 신청·포인트 결제·보증금·환불처럼 **돈과 정원이 함께 움직이는 동시 요청**을 일관되게 처리하는 것을 목적으로 합니다.

### 1.2 적용 환경

| 구분 | 내용 |
| --- | --- |
| 데이터베이스 | H2 (기본·개발, 파일 DB `./data/event_platform` — 서버를 다시 켜도 데이터 유지), MySQL 8.0 (로컬 통합), Supabase PostgreSQL (배포) |
| 데이터 접근 | Spring Data JPA + Hibernate 7.4 (Spring Boot 4.1.2, Java 21) |
| 스키마 생성 | JPA 자동 생성 — 프로필별 H2·MySQL·Supabase 모두 `update` (`application.yml` 기본값은 `create`). 번역 테이블 3개는 수동 SQL |
| 시간 저장 | UTC 저장 (`hibernate.jdbc.time_zone: UTC`, MySQL `SET time_zone = '+00:00'`), 화면은 KST 표시 |
| 기본 데이터 | `src/main/resources/db/demo-data.sql` — 모든 프로필에서 서버 시작 때 실행, **없는 행만** 추가 (테스트 계정 3개, 카테고리 4개). 예전 시드 `db/local-mysql/data.sql`은 남아 있지만 자동 실행하지 않음 |

### 1.3 설계 원칙

- 모든 테이블은 `BIGINT` 자동 증가(`GenerationType.IDENTITY`) ID를 기본 키로 사용합니다.
- 테이블 간 참조는 모두 숫자 ID 외래 키로 연결합니다. 이메일·사업자번호는 UNIQUE로만 사용합니다.
- 비밀번호는 평문이 아닌 BCrypt 해시만 저장합니다 (`users.password_hash`, `company_tb.password`).
- 상태값은 모두 `@Enumerated(EnumType.STRING)` 문자열로 저장합니다. 숫자 순서값(ORDINAL)은 사용하지 않습니다.
- 회원·기업·행사·신청은 **행을 삭제하지 않고 상태값으로 관리**합니다. 예외는 아래 두 가지입니다.
  - 신청 이력이 없는 회차의 물리 삭제 (`deleteIfNoRegistrationHistory`)
  - 관심 행사 해제, 후기 좋아요 취소
  - 본인 후기 삭제 (좋아요 행을 먼저 지운 뒤 후기 삭제)
- 포인트 잔액은 `users.point`, `company_tb.point`에 스냅샷으로 저장합니다. 충전(`payment_tb`), 사용(`purchase_tb`, `deposit_tb`), 반환(`refund_tb`) 내역은 각 테이블에 남깁니다.
- 신청 시점의 참가비는 `purchase_tb.price`에 저장합니다. 이후 회차 참가비가 바뀌어도 환불 금액은 결제 당시 금액이 기준입니다.
- 정원 확인, 포인트 차감, 신청 저장은 **회차 행 잠금을 포함한 하나의 트랜잭션**에서 처리합니다.
- 신청 취소·거절과 포인트 환불, 대기자 승격은 하나의 트랜잭션입니다. 환불이 실패하면 취소도 롤백됩니다.
- 신청 상태가 바뀔 때마다 `registration_history`에 이력을 남깁니다. 기업 심사는 `company_review_history`에 남깁니다.

---

## 2. 테이블 목록

| 영역 | 테이블 | 설명 |
| --- | --- | --- |
| 회원 | `users` | 개인 회원과 관리자 계정, 권한, 포인트 잔액, 계정 상태 |
| 기업 | `company_tb` | 주최 기업 계정, 사업자 정보, 심사 상태, 포인트 잔액 |
| 기업 | `company_review_history` | 관리자의 기업 심사(승인·반려·보완·정지) 이력 |
| 행사 | `event_category_tb` | 행사 카테고리 |
| 행사 | `events` | 행사 기본 정보, 장소, 심사·공개 상태 |
| 행사 | `event_sessions` | 행사 회차별 일정, 모집 기간, 정원, 참가비, 상태 |
| 행사 | `event_files` | 행사 대표 이미지 메타데이터 (행사당 1건) |
| 행사 | `event_cancels` | 기업의 회차 취소 신청과 관리자 처리 상태 |
| 행사 | `event_favorites` | 회원의 관심 행사 |
| 행사 | `event_review` | 회차 참가 후기 |
| 행사 | `event_review_like` | 후기 좋아요 (회원당 1회) |
| 신청 | `registrations` | 회차 참가 신청, 접수 번호, 신청 상태 |
| 신청 | `registration_history` | 신청 상태 변경 이력 |
| 출석 | `attendances` | QR 출석 기록 (신청당 1건) |
| 커뮤니티 | `community_members` | 회차 커뮤니티 참여자와 퇴장 사유 |
| 커뮤니티 | `community_messages` | 회차 커뮤니티 채팅·입장·퇴장 메시지 |
| 커뮤니티 | `community_notices` | 회차 커뮤니티 공지 (회차당 1건) |
| 포인트 | `payment_tb` | 외부 결제(네이버페이·카카오페이)를 통한 포인트 충전 |
| 포인트 | `purchase_tb` | 회원의 회차 참가비 포인트 결제 |
| 포인트 | `deposit_tb` | 기업의 회차 보증금 포인트 결제 (회차당 1건) |
| 포인트 | `refund_tb` | 회원 참가비 환불, 기업 보증금 환불 기록 |
| 번역 (선택) | `event_translation` | 행사 제목·요약·설명의 언어별 번역 결과 |
| 번역 (선택) | `translation_job` | 번역 요청 대기열 (재시도·점유 시간 관리) |
| 번역 (선택) | `translation_budget` | Gemini 호출 수 제한 (분당·하루) |

비회원(GUEST)은 로그인하지 않은 사용자이므로 DB에 저장하지 않습니다. 이메일 인증 코드는 DB가 아니라 서버 메모리(세션)에서 관리합니다.

번역 테이블 3개는 JPA 엔티티가 아니라 JDBC(`TranslationStore`)로 접근하며, `db/manual/event-translation.sql`을 직접 실행해야 생깁니다. 테이블이 없으면 번역 없이 한국어 원문을 보여 줍니다.

---

## 3. 테이블 상세 설계

> 데이터 타입은 MySQL 8.0 기준입니다. `String`은 길이 지정이 없으면 `VARCHAR(255)`, `LocalDateTime`·`Instant`·`Timestamp`는 `DATETIME(6)`, `LocalDate`는 `DATE`, `int`는 `INT`로 생성됩니다.

### 3.1 `users`

개인 회원(`MEMBER`)과 관리자(`ADMIN`)를 하나의 테이블에서 관리합니다.

| 컬럼 | 데이터 타입 | NULL | 기본값 | 키·제약조건 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BIGINT` | 불가 | 자동 증가 | PK | 회원 고유번호 |
| `email_normalized` | `VARCHAR(255)` | 불가 | 없음 | UNIQUE | 소문자로 정규화한 로그인 이메일 |
| `password_hash` | `VARCHAR(255)` | 불가 | 없음 |  | BCrypt 비밀번호 해시 |
| `display_name` | `VARCHAR(100)` | 불가 | 없음 | UNIQUE | 화면에 표시되는 닉네임 |
| `role` | `ENUM('MEMBER','ADMIN')` | 불가 | (앱) `MEMBER` |  | 회원 권한 |
| `point` | `INT` | 불가 | (앱) `0` |  | 보유 포인트 잔액 |
| `status` | `ENUM('ACTIVE','SUSPENDED','WITHDRAWN')` | 불가 | (앱) `ACTIVE` |  | 계정 상태 |
| `preferred_locale` | `VARCHAR(10)` | 가능 | 없음 |  | 선호 언어 (`ko`, `en`, `ja`, `zh-CN`) |
| `email_verified_at` | `DATETIME(6)` | 가능 | 없음 |  | 이메일 인증 완료 시각 |
| `withdrawn_at` | `DATETIME(6)` | 가능 | 없음 |  | 탈퇴 처리 시각 |
| `created_at` | `DATETIME(6)` | 불가 | 저장 시각 | 수정 불가 | 가입 일시 |

#### 회원 규칙

- 회원가입은 이메일 인증(유효 5분, 재발송 60초 후, 실패 5회 제한)을 마친 뒤 저장합니다.
- 이메일은 소문자로 정규화한 값으로 저장하고 중복을 검사합니다. 닉네임도 중복될 수 없습니다.
- 로그인은 `status = 'ACTIVE'`인 계정만 허용합니다.
- 회원 상태는 관리자만 `/admin/members/{id}/status`에서 `ACTIVE ↔ SUSPENDED`로 변경합니다. `WITHDRAWN` 계정은 변경할 수 없습니다.
- **회원 본인의 탈퇴 화면은 없습니다.** `WITHDRAWN`은 시드·DB에서만 지정되는 상태입니다.
- 관리자 권한은 화면에서 부여하지 않으며 시드 데이터나 DB에서 지정합니다.
- 포인트 잔액은 충전·결제·환불 트랜잭션에서만 변경하고, 변경 전에 회원 행을 잠급니다.
- 평문 비밀번호는 DB, 로그, 예외 메시지에 남기지 않습니다.

### 3.2 `company_tb`

행사를 등록하는 주최 기업 계정입니다. 개인 회원과 별도 테이블·별도 세션(`sessionCompany`)으로 관리합니다.

| 컬럼 | 데이터 타입 | NULL | 기본값 | 키·제약조건 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BIGINT` | 불가 | 자동 증가 | PK | 기업 고유번호 |
| `name` | `VARCHAR(50)` | 불가 | 없음 |  | 기업명 |
| `email` | `VARCHAR(255)` | 불가 | 없음 | UNIQUE | 로그인 이메일 |
| `password` | `VARCHAR(255)` | 불가 | 없음 |  | BCrypt 비밀번호 해시 |
| `business_number` | `VARCHAR(10)` | 불가 | 없음 | UNIQUE | 사업자등록번호 (숫자 10자리) |
| `representative_name` | `VARCHAR(50)` | 불가 | 없음 |  | 대표자명 |
| `opened_on` | `DATE` | 불가 | 없음 |  | 개업일 |
| `address` | `VARCHAR(255)` | 불가 | 없음 |  | 사업장 주소 |
| `business_certificate_file_name` | `VARCHAR(255)` | 가능 | 없음 |  | 사업자등록증 저장 파일명 |
| `contact_person_name` | `VARCHAR(20)` | 불가 | 없음 |  | 담당자명 |
| `contact_person_phone` | `VARCHAR(13)` | 불가 | 없음 |  | 담당자 연락처 |
| `status` | `ENUM('PENDING','APPROVED','REJECTED','FEEDBACK_NEEDED','SUSPENDED')` | 불가 | (앱) `PENDING` |  | 기업 심사 상태 |
| `point` | `INT` | 불가 | (앱) `0` |  | 보유 포인트 잔액 |
| `created_at` | `DATETIME(6)` | 불가 | 저장 시각 |  | 가입 일시 |
| `business_verification_status` | `ENUM('NOT_CHECKED','MATCHED','MISMATCHED','ERROR')` | 불가 | (앱) `NOT_CHECKED` |  | 국세청 사업자 진위 확인 결과 |
| `email_verified_at` | `DATETIME(6)` | 가능 | 없음 |  | 이메일 인증 완료 시각 |
| `review_feedback` | `TEXT` | 가능 | 없음 |  | 관리자 보완 요청·반려 사유 |

#### 기업 규칙

- 가입 시 국세청 API(`api.odcloud.kr`)로 사업자 진위를 확인하고 결과를 `business_verification_status`에 저장합니다.
- 가입 직후 상태는 `PENDING`이며, 관리자가 승인하면 `APPROVED`, 보완 요청하면 `FEEDBACK_NEEDED`가 됩니다. 보완 후 재심사를 요청하면 `PENDING`으로 돌아갑니다.
- `REJECTED`, `SUSPENDED`는 enum과 로그인 차단 로직에만 있고, 현재 이 상태로 바꾸는 화면·코드는 없습니다 (시드·DB에서만 지정).
- `PENDING`, `FEEDBACK_NEEDED`는 로그인은 가능하지만 행사 등록과 보증금 결제는 할 수 없습니다.
- `REJECTED`, `SUSPENDED`는 로그인할 수 없습니다.
- 보증금 결제는 `status = 'APPROVED'`일 때만 허용합니다.
- 사업자등록증 파일은 디스크(`uploads/`)에 저장하고, DB에는 파일명만 저장합니다 (파일 10MB, 요청 12MB 제한).

### 3.3 `company_review_history`

| 컬럼 | 데이터 타입 | NULL | 기본값 | 키·제약조건 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BIGINT` | 불가 | 자동 증가 | PK | 심사 이력 번호 |
| `company_id` | `BIGINT` | 불가 | 없음 | FK → `company_tb.id` | 심사 대상 기업 |
| `reviewer_id` | `BIGINT` | 불가 | 없음 | FK → `users.id` | 심사한 관리자 |
| `from_status` | `ENUM(기업 상태)` (길이 30) | 불가 | 없음 |  | 변경 전 기업 상태 |
| `to_status` | `ENUM(기업 상태)` (길이 30) | 불가 | 없음 |  | 변경 후 기업 상태 |
| `feedback` | `TEXT` | 가능 | 없음 |  | 보완 요청·반려 사유 |
| `created_at` | `DATETIME(6)` | 불가 | 저장 시각 |  | 심사 일시 |

#### 기업 심사 규칙

- 관리자가 기업 상태를 바꿀 때 기업 행을 잠근 뒤(`CompanyRepository.LockFindById`) 상태를 다시 확인합니다.
- 상태 변경과 이력 INSERT는 같은 트랜잭션입니다. 이력은 수정·삭제하지 않습니다.

### 3.4 `event_category_tb`

| 컬럼 | 데이터 타입 | NULL | 기본값 | 키·제약조건 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BIGINT` | 불가 | 자동 증가 | PK | 카테고리 번호 |
| `name` | `VARCHAR(100)` | 불가 | 없음 |  | 카테고리명 |

- 카테고리 관리(`/categories/**`)는 관리자만 할 수 있습니다.

### 3.5 `events`

| 컬럼 | 데이터 타입 | NULL | 기본값 | 키·제약조건 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BIGINT` | 불가 | 자동 증가 | PK | 행사 번호 |
| `company_id` | `BIGINT` | 불가 | 없음 | FK → `company_tb.id` | 주최 기업 |
| `category_id` | `BIGINT` | 불가 | 없음 | FK → `event_category_tb.id` | 카테고리 |
| `address` | `VARCHAR(300)` | 불가 | 없음 |  | 행사 주소 |
| `postal_code` | `VARCHAR(5)` | 가능 | 없음 |  | 우편번호 |
| `place_name` | `VARCHAR(200)` | 가능 | 없음 |  | 장소명 |
| `title` | `VARCHAR(255)` | 불가 | 없음 |  | 행사 제목 |
| `summary` | `VARCHAR(255)` | 불가 | 없음 |  | 목록용 짧은 요약 |
| `status` | `ENUM('PENDING_REVIEW','FEEDBACK_REQUIRED','PUBLISHED','PAID_READY','COMPLETED','CANCELLED')` | 불가 | (앱) `PENDING_REVIEW` |  | 행사 심사·공개 상태 |
| `description` | `VARCHAR(255)` | 불가 | 없음 |  | 상세 설명 |
| `published_at` | `DATETIME(6)` | 가능 | 없음 |  | 공개 일시 (보증금 결제 완료 시) |
| `cancelled_at` | `DATETIME(6)` | 가능 | 없음 |  | 취소 일시 |
| `cancellation_reason` | `VARCHAR(255)` | 가능 | 없음 |  | 취소 사유 |
| `feedback_message` | `VARCHAR(1000)` | 가능 | 없음 |  | 관리자 보완 요청 내용 |
| `created_at` | `DATETIME(6)` | 불가 | 저장 시각 |  | 등록 일시 |

#### 행사 규칙

- 등록 직후 `PENDING_REVIEW` → 관리자가 승인하면 `PAID_READY`, 보완 요청하면 `FEEDBACK_REQUIRED`가 됩니다.
- 보완 후 재심사를 요청하면 기존 행사·회차를 유지한 채 `PENDING_REVIEW`로 돌아가고 `feedback_message`를 비웁니다.
- 모든 회차의 보증금이 `PAID`가 되면 `PUBLISHED`로 바꾸고 `published_at`을 기록합니다.
- 결제 실패나 잔액 부족이면 `PAID_READY`를 유지하고 보증금 행을 만들지 않습니다.
- `description`은 길이를 지정하지 않아 MySQL에서 `VARCHAR(255)`로 생성됩니다. 입력 검증에는 길이 제한이 없으므로 긴 설명은 저장할 때 오류가 날 수 있습니다 (→ 12장 확인 항목).

### 3.6 `event_sessions`

회차가 정원·모집 기간·참가비·상태의 단위입니다. 회차를 입력하지 않으면 기본 회차 1개를 만듭니다.

| 컬럼 | 데이터 타입 | NULL | 기본값 | 키·제약조건 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BIGINT` | 불가 | 자동 증가 | PK | 회차 번호 |
| `event_id` | `BIGINT` | 불가 | 없음 | FK → `events.id` | 소속 행사 |
| `name` | `VARCHAR(255)` | 불가 | 없음 |  | 회차명 |
| `capacity` | `INT` | 불가 | 없음 |  | 정원 (기본 회차는 `2147483647`) |
| `starts_at` | `DATETIME(6)` | 불가 | 없음 |  | 회차 시작 일시 |
| `ends_at` | `DATETIME(6)` | 불가 | 없음 |  | 회차 종료 일시 |
| `apply_start_at` | `DATETIME(6)` | 불가 | 없음 |  | 모집 시작 일시 |
| `apply_end_at` | `DATETIME(6)` | 불가 | 없음 |  | 모집 마감 일시 |
| `occupied_count` | `INT` | 불가 | (앱) `0` |  | 확정으로 점유된 좌석 수 |
| `next_reception_number` | `INT` | 불가 | (앱) `1` |  | 다음에 발급할 접수 번호 |
| `hold_duration_seconds` | `INT` | 불가 | (앱) `0` |  | 좌석 점유 시간 (현재 미사용) |
| `pricing_type` | `VARCHAR(255)` | 불가 | 없음 |  | 참가비 유형 (`FREE`, `PAID`) |
| `fee` | `INT` | 불가 | 없음 |  | 참가비 (포인트) |
| `reservation_deposit_points` | `INT` | 불가 | (앱) `0` |  | 예약 보증 포인트 (현재 미사용) |
| `minimum_participants` | `INT` | 불가 | (앱) `1` |  | 최소 인원 (현재 미사용) |
| `minimum_check_at` | `DATETIME(6)` | 불가 | (앱) `ends_at` |  | 최소 인원 확인 시점 (현재 미사용) |
| `status` | `ENUM('SCHEDULED','IN_PROGRESS','COMPLETED','CANCELLED')` | 불가 | (앱) `SCHEDULED` |  | 회차 진행 상태 |
| `created_at` | `DATETIME(6)` | 불가 | 저장 시각 |  | 등록 일시 |

#### 회차 규칙

- 신청 가능 조건: 행사 `PUBLISHED` + 회차 `SCHEDULED` + 모집 기간 안 + 회차 시작 전.
- `occupied_count < capacity`이면 즉시 확정(`CONFIRMED`), 정원이 차면 자동으로 대기(`WAITING`)가 됩니다. 대기 신청도 참가비를 먼저 결제합니다.
- 접수 번호는 `next_reception_number`에서 발급한 뒤 1 증가시킵니다. 회차 행을 잠근 상태에서만 발급합니다.
- 확정 신청이 취소·거절되면 좌석을 반납하고 가장 앞선 대기자를 승격합니다.
- 회차 수정은 보완 요청(`FEEDBACK_REQUIRED`)된 행사에서만 가능하며, 정원이 늘면 대기자를 승격합니다.
- 회차 삭제: 신청 이력이 없으면 행을 삭제하고, 신청 이력이 있으면 `CANCELLED`로 바꿉니다.
- 보증금 납부 시 회차 시작 시각에 `IN_PROGRESS`로 바꾸는 작업을 메모리에 예약합니다. `EventSessionScheduler`(`0 0 */4 * * *`)는 종료된 `IN_PROGRESS` 회차를 `COMPLETED`로 바꾸고 기업 보증금을 반환합니다. (서버 재시작 시 시작 예약이 사라지는 문제: 통합 테스트 #12)

### 3.7 `event_files`

| 컬럼 | 데이터 타입 | NULL | 기본값 | 키·제약조건 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BIGINT` | 불가 | 자동 증가 | PK | 파일 번호 |
| `event_id` | `BIGINT` | 불가 | 없음 | FK → `events.id`, UNIQUE (`uk_event_file_event_id`) | 대표 이미지의 행사 |
| `storage_key` | `VARCHAR(255)` | 불가 | 없음 |  | 디스크 저장 경로·파일 키 |

- 행사 한 건에는 대표 이미지 한 건만 연결합니다. 이미지 원본은 `uploads/files/`에 저장합니다.

### 3.8 `event_cancels`

| 컬럼 | 데이터 타입 | NULL | 기본값 | 키·제약조건 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BIGINT` | 불가 | 자동 증가 | PK | 취소 신청 번호 |
| `event_session_id` | `BIGINT` | 불가 | 없음 | FK → `event_sessions.id` | 취소할 회차 |
| `reason` | `VARCHAR(255)` | 불가 | 없음 |  | 취소 사유 (1–255자) |
| `status` | `ENUM('PENDING','APPROVED','REJECTED')` | 불가 | (앱) `PENDING` |  | 관리자 처리 상태 |
| `created_at` | `DATETIME(6)` | 불가 | 저장 시각 | 수정 불가 | 취소 신청 일시 (보증금 환불 기준일) |

#### 회차 취소 규칙

- 기업은 자기 회차 중 `SCHEDULED` 상태인 회차만 취소를 신청할 수 있습니다.
- 같은 회차에 `PENDING` 신청이 이미 있으면 다시 신청할 수 없습니다.
- 관리자 승인 시 한 트랜잭션에서 처리: 회차 `CANCELLED` → 참가자 전액 환불 → 신청 일괄 취소 → 기업 보증금 환불 → 취소 신청 `APPROVED`.
- 보증금 환불 금액은 **승인일이 아니라 취소 신청일(`created_at`)** 기준으로 계산합니다.

### 3.9 `event_favorites`

| 컬럼 | 데이터 타입 | NULL | 기본값 | 키·제약조건 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BIGINT` | 불가 | 자동 증가 | PK | 관심 번호 |
| `user_id` | `BIGINT` | 불가 | 없음 | FK → `users.id` | 회원 |
| `event_id` | `BIGINT` | 불가 | 없음 | FK → `events.id` | 행사 |
| `created_at` | `DATETIME(6)` | 가능 | 저장 시각 |  | 등록 일시 |

- `(user_id, event_id)` UNIQUE(`uk_event_favorite_user_event`): 같은 행사를 두 번 관심 등록할 수 없습니다. 해제하면 행을 삭제합니다.

### 3.10 `event_review`

| 컬럼 | 데이터 타입 | NULL | 기본값 | 키·제약조건 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BIGINT` | 불가 | 자동 증가 | PK | 후기 번호 |
| `event_session_id` | `BIGINT` | 불가 | 없음 | FK → `event_sessions.id` | 참가한 회차 |
| `user_id` | `BIGINT` | 불가 | 없음 | FK → `users.id` | 작성자 |
| `content` | `VARCHAR(255)` | 불가 | 없음 |  | 후기 내용 |
| `like_count` | `INT` | 불가 | (앱) `0` |  | 좋아요 수 (집계 캐시) |
| `created_at` | `DATETIME(6)` | 불가 | 저장 시각 |  | 작성 일시 |

### 3.11 `event_review_like`

| 컬럼 | 데이터 타입 | NULL | 기본값 | 키·제약조건 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BIGINT` | 불가 | 자동 증가 | PK | 좋아요 번호 |
| `event_review_id` | `BIGINT` | 불가 | 없음 | FK → `event_review.id` | 후기 |
| `user_id` | `BIGINT` | 불가 | 없음 | FK → `users.id` | 좋아요 누른 회원 |

- `(event_review_id, user_id)` UNIQUE: 회원 한 명은 한 후기에 좋아요를 한 번만 누를 수 있습니다.
- 좋아요 추가·취소와 `event_review.like_count` 증감은 같은 트랜잭션입니다.

### 3.12 `registrations`

| 컬럼 | 데이터 타입 | NULL | 기본값 | 키·제약조건 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BIGINT` | 불가 | 자동 증가 | PK | 신청 번호 |
| `user_id` | `BIGINT` | 불가 | 없음 | FK → `users.id` | 신청 회원 |
| `event_session_id` | `BIGINT` | 불가 | 없음 | FK → `event_sessions.id` | 신청 회차 |
| `status` | `ENUM('CONFIRMED','PENDING','WAITING','CANCELLED','REJECTED')` (길이 20) | 불가 | 없음 |  | 신청 상태 |
| `reception_number` | `INT` | 불가 | 없음 |  | 회차 내 접수 번호 (대기 순번 기준) |
| `created_at` | `DATETIME(6)` | 가능 | 저장 시각 |  | 신청 일시 |
| `updated_at` | `DATETIME(6)` | 가능 | 수정 시각 |  | 상태 변경 일시 |
| `purchase_id` | `BIGINT` | 가능 | 없음 | FK → `purchase_tb.id`, UNIQUE (1:1) | 참가비 결제 내역 |

#### 신청 규칙

- 개인 회원(`ACTIVE`)만 신청할 수 있습니다. 기업·관리자는 신청할 수 없습니다.
- 같은 회차에 진행 중인 신청(`CONFIRMED`, `PENDING`, `WAITING`)이 있으면 중복 신청할 수 없습니다. 취소·거절된 신청은 다시 신청할 수 있으므로 `(user_id, event_session_id)`에 UNIQUE를 두지 않고 애플리케이션에서 검사합니다.
- 무료(0P) 회차도 0P `purchase_tb` 행을 만들어 신청과 연결합니다.
- `PENDING`은 이전 승인제 방식의 호환용 상태입니다. 신규 신청에서는 만들지 않습니다.
- 본인 취소 환불 정책 (회차 시작일 기준):

```text
4일 이상 전        → 전액 환불
3일 전             → 2/3 환불
2일 전             → 1/2 환불
1일 전 · 당일      → 환불 0P (취소는 가능)
회차 시작 후        → 취소 불가
대기(WAITING) 취소 → 날짜와 관계없이 전액
기업 거절(REJECTED) → 전액 (회차 시작 전까지만 거절 가능)
```

### 3.13 `registration_history`

| 컬럼 | 데이터 타입 | NULL | 기본값 | 키·제약조건 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BIGINT` | 불가 | 자동 증가 | PK | 이력 번호 |
| `registration_id` | `BIGINT` | 불가 | 없음 | FK → `registrations.id` | 대상 신청 |
| `changed_status` | `ENUM(신청 상태)` (길이 50) | 불가 | 없음 |  | 변경된 상태 |
| `processed_by_user_id` | `BIGINT` | 가능 | 없음 | FK → `users.id` | 처리한 회원 (기업 거절·시스템 승격은 NULL) |
| `reason` | `VARCHAR(255)` | 가능 | 없음 |  | 사유 (`참가 신청`, `본인 취소`, `주최자 거절 (companyId=…)`, `선행 대기자 승격` 등) |
| `created_at` | `DATETIME(6)` | 불가 | 저장 시각 |  | 변경 일시 |

- 처리자가 기업이면 `processed_by_user_id`에 넣을 수 없으므로 NULL로 두고 `reason`에 기업 ID를 남깁니다.

### 3.14 `attendances`

| 컬럼 | 데이터 타입 | NULL | 기본값 | 키·제약조건 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BIGINT` | 불가 | 자동 증가 | PK | 출석 번호 |
| `registration_id` | `BIGINT` | 불가 | 없음 | FK → `registrations.id`, UNIQUE (1:1) | 출석한 신청 |
| `attempt_no` | `INT` | 불가 | 없음 |  | 출석 시도 번호 |
| `checked_by` | `BIGINT` | 불가 | 없음 | (FK 없음) | 확인자 = QR을 띄운 주최 기업 ID |
| `attended_at` | `DATETIME(6)` | 불가 | 없음 |  | 출석 시각 |
| `created_at` | `DATETIME(6)` | 불가 | 저장 시각 |  | 저장 일시 |

#### 출석 규칙

- 주최 기업이 QR을 띄우고, `CONFIRMED` 신청 회원이 QR을 스캔해 출석합니다.
- 출석 가능 시간: **회차 시작 30분 전 – 회차 종료 시각**.
- 신청 한 건당 출석은 한 건입니다. 저장 전에 회차 행을 잠가 중복 저장을 막습니다.
- `checked_by`는 FK가 없는 숫자 컬럼이므로, 기업 ID가 맞는지는 애플리케이션에서 보장합니다.

### 3.15 `community_members`

| 컬럼 | 데이터 타입 | NULL | 기본값 | 키·제약조건 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BIGINT` | 불가 | 자동 증가 | PK | 참여 번호 |
| `event_session_id` | `BIGINT` | 불가 | 없음 | FK → `event_sessions.id` | 회차 커뮤니티 |
| `user_id` | `BIGINT` | 불가 | 없음 | FK → `users.id` | 참여 회원 |
| `joined_at` | `DATETIME(6)` | 불가 | 없음 |  | 입장 일시 |
| `left_at` | `DATETIME(6)` | 가능 | 없음 |  | 퇴장 일시 (참여 중이면 NULL) |
| `left_reason` | `ENUM('CANCELLED','REJECTED','CLOSED','EVENT_CANCELLED')` (길이 20) | 가능 | 없음 |  | 퇴장 사유 |

- `(event_session_id, user_id)` UNIQUE(`uk_community_member_session_user`): 회차당 회원 한 명은 한 행만 가집니다. 다시 확정되면 같은 행의 `left_at`, `left_reason`을 비워 재입장시킵니다.
- 신청이 `CONFIRMED`가 되면 입장, 취소·거절·회차 취소·커뮤니티 종료 시 퇴장합니다 (신청 상태 변경 이벤트로 처리).

### 3.16 `community_messages`

| 컬럼 | 데이터 타입 | NULL | 기본값 | 키·제약조건 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BIGINT` | 불가 | 자동 증가 | PK | 메시지 번호 |
| `event_session_id` | `BIGINT` | 불가 | 없음 | FK → `event_sessions.id` | 회차 커뮤니티 |
| `user_id` | `BIGINT` | 가능 | 없음 | FK → `users.id` | 작성 회원 (기업 작성이면 NULL) |
| `company_id` | `BIGINT` | 가능 | 없음 | FK → `company_tb.id` | 작성 기업 (회원 작성이면 NULL) |
| `kind` | `ENUM('CHAT','JOIN','LEAVE')` (길이 10) | 불가 | 없음 |  | 메시지 종류 |
| `content` | `VARCHAR(500)` | 불가 | 없음 |  | 내용 |
| `created_at` | `DATETIME(6)` | 불가 | 저장 시각 |  | 작성 일시 |

- `user_id`와 `company_id` 중 하나만 값이 있어야 합니다 (애플리케이션 검사).
- 인덱스 `idx_community_message_session_id (event_session_id, id)`: 회차별 메시지를 번호 순서로 이어서 조회합니다.

### 3.17 `community_notices`

| 컬럼 | 데이터 타입 | NULL | 기본값 | 키·제약조건 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BIGINT` | 불가 | 자동 증가 | PK | 공지 번호 |
| `event_session_id` | `BIGINT` | 불가 | 없음 | FK → `event_sessions.id`, UNIQUE (`uk_community_notice_session`) | 회차 커뮤니티 |
| `company_id` | `BIGINT` | 불가 | 없음 | FK → `company_tb.id` | 작성 기업 |
| `content` | `VARCHAR(500)` | 불가 | 없음 |  | 공지 내용 |
| `updated_at` | `DATETIME(6)` | 불가 | 저장 시각 |  | 마지막 수정 일시 |

#### 커뮤니티 공통 규칙

- 커뮤니티는 회차 종료일 다음 날 0시에 닫힙니다 (`0 0 0 * * *`). 종료일 11시에 종료 안내를 보냅니다 (`0 0 11 * * *`).
- 공지는 주최 기업만 작성·수정할 수 있으며, 회차당 한 건을 덮어씁니다.

### 3.18 `payment_tb`

| 컬럼 | 데이터 타입 | NULL | 기본값 | 키·제약조건 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BIGINT` | 불가 | 자동 증가 | PK | 충전 번호 |
| `user_id` | `BIGINT` | 가능 | 없음 | FK → `users.id` | 충전 회원 (기업 충전이면 NULL) |
| `company_id` | `BIGINT` | 가능 | 없음 | FK → `company_tb.id` | 충전 기업 (회원 충전이면 NULL) |
| `status` | `ENUM('READY','PAID','CANCELED')` | 불가 | (앱) `READY` |  | 결제 상태 |
| `amount` | `INT` | 불가 | 없음 |  | 충전 금액 |
| `paid_at` | `DATETIME(6)` | 가능 | 없음 |  | 결제 완료 일시 |
| `payment_id` | `VARCHAR(255)` | 불가 | 없음 | UNIQUE | 외부 결제(PortOne) 결제 ID |
| `type_status` | `ENUM('NAVER','KAKAO')` | 불가 | 없음 |  | 결제 수단 |

- 결제창을 열기 전에 `READY` 행을 만들고, 결제 완료 콜백에서 `payment_id`로 행을 잠근 뒤 `PAID`로 바꾸고 포인트를 충전합니다.

### 3.19 `purchase_tb`

| 컬럼 | 데이터 타입 | NULL | 기본값 | 키·제약조건 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BIGINT` | 불가 | 자동 증가 | PK | 구매 번호 |
| `user_id` | `BIGINT` | 가능 | 없음 | FK → `users.id` | 결제 회원 |
| `company_id` | `BIGINT` | 가능 | 없음 | FK → `company_tb.id` | 참가비를 받는 주최 기업 |
| `event_session_id` | `BIGINT` | 불가 | 없음 | FK → `event_sessions.id` | 결제 대상 회차 |
| `purchased_at` | `DATETIME(6)` | 가능 | 저장 시각 |  | 결제 일시 |
| `status` | `ENUM('PURCHASED','REFUNDED')` | 불가 | (앱) `PURCHASED` |  | 결제 상태 |
| `price` | `INT` | 가능 | 없음 |  | 결제 당시 참가비 (환불 계산 기준) |

- 재신청이 가능하므로 `(user_id, event_session_id)`에 UNIQUE를 두지 않습니다.

### 3.20 `deposit_tb`

| 컬럼 | 데이터 타입 | NULL | 기본값 | 키·제약조건 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BIGINT` | 불가 | 자동 증가 | PK | 보증금 번호 |
| `company_id` | `BIGINT` | 불가 | 없음 | FK → `company_tb.id` | 납부 기업 |
| `event_session_id` | `BIGINT` | 불가 | 없음 | FK → `event_sessions.id`, UNIQUE (1:1) | 대상 회차 |
| `status` | `ENUM('READY','PAID','RETURN','REFUNDED')` | 불가 | (앱) `READY` |  | 보증금 상태 |
| `paid_at` | `DATETIME(6)` | 가능 | 없음 |  | 납부 일시 |
| `amount` | `INT` | 불가 | (앱) `150000` |  | 보증금 (`Deposit.SESSION_DEPOSIT`) |

#### 보증금 규칙

- 회차 한 건당 보증금 150,000P를 한 번만 납부합니다.
- 행사 `PAID_READY` + 회차 `SCHEDULED` + 기업 `APPROVED`일 때만 납부할 수 있습니다.
- 회차 정상 종료(`COMPLETED`) → `RETURN`(전액 반환, 환불 내역은 남기지 않음).
- 관리자가 회차 취소를 승인 → `REFUNDED`(취소 신청일 기준 정책으로 계산한 금액 반환).

### 3.21 `refund_tb`

| 컬럼 | 데이터 타입 | NULL | 기본값 | 키·제약조건 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `id` | `BIGINT` | 불가 | 자동 증가 | PK | 환불 번호 |
| `user_id` | `BIGINT` | 가능 | 없음 | FK → `users.id` | 환불 받은 회원 |
| `company_id` | `BIGINT` | 가능 | 없음 | FK → `company_tb.id` | 환불 받은 기업 |
| `created_at` | `DATETIME(6)` | 가능 | 저장 시각 |  | 환불 일시 |
| `status` | `ENUM('REJECTED','PENDING','REFUND')` | 불가 | (앱) 회원 `REFUND` / 기업 `PENDING` |  | 환불 상태 |
| `purchase_id` | `BIGINT` | 가능 | 없음 | FK → `purchase_tb.id` | 환불한 참가비 결제 (회원) |
| `deposit_id` | `BIGINT` | 가능 | 없음 | FK → `deposit_tb.id`, UNIQUE | 환불한 보증금 (기업) |
| `reason` | `VARCHAR(800)` | 가능 | 없음 |  | 환불 사유 |
| `amount` | `INT` | 불가 | 없음 |  | 실제 환불 금액 |

- 회원 환불은 `user_id + purchase_id`, 기업 환불은 `company_id + deposit_id` 조합을 사용합니다.
- 회원 환불은 저장 즉시 `REFUND`(완료)입니다. 기업 환불만 `PENDING` → `REFUND` 단계를 가집니다.

---

### 3.22 번역 테이블 (선택, 최종 main 추가)

`db/manual/event-translation.sql` (PostgreSQL·H2 문법). 자동 실행되지 않으며, 실행 후 `GEMINI_TRANSLATION_WORKER_ENABLED=true`로 번역 작업자를 켭니다.

| 테이블 | 주요 컬럼 | 제약조건 |
| --- | --- | --- |
| `event_translation` | `event_id`, `locale`, `translated_title`(1024), `translated_summary`(4096), `translated_description`(TEXT), `source_hash`, `status`, `translated_at` | FK `events(id)` ON DELETE CASCADE, UNIQUE(`event_id`, `locale`), `status = 'COMPLETED'`만 허용 |
| `translation_job` | `event_id`, `target_locale`, `source_hash`, `status`(PENDING / PROCESSING / COMPLETED / FAILED), `retry_count`, `next_retry_at`, `lease_token`, `lease_until`, `last_error` | FK `events(id)` ON DELETE CASCADE, UNIQUE(`event_id`, `target_locale`, `source_hash`), 인덱스 2개 |
| `translation_budget` | `minute_start`, `minute_count`, `day_start`, `day_count`, `blocked_until` | `id = 1` 한 행만 사용 |

- `source_hash`로 원문이 바뀌었는지 확인합니다. 원문이 바뀌면 새 번역 요청이 생기고, 바뀌기 전 번역은 쓰지 않습니다.
- 영어는 행사가 공개·수정될 때, 일본어·중국어는 해당 언어로 처음 볼 때 번역을 요청합니다.

## 4. 테이블 관계

| 테이블 A | 테이블 B | 관계 | 설명 |
| --- | --- | --- | --- |
| `company_tb` | `events` | 1:N | 기업 하나는 여러 행사를 등록하고, 행사는 한 기업에 속합니다. |
| `event_category_tb` | `events` | 1:N | 카테고리 하나에 여러 행사가 속합니다. |
| `events` | `event_sessions` | 1:N | 행사 하나는 여러 회차를 가집니다 (최소 1개). |
| `events` | `event_files` | 1:1 | 행사 하나에 대표 이미지 하나만 연결합니다. |
| `users` · `events` | `event_favorites` | 1:N · 1:N | 회원과 행사의 N:M 관심 관계를 연결 테이블로 표현합니다. |
| `event_sessions` | `registrations` | 1:N | 회차 하나에 여러 신청이 들어옵니다. |
| `users` | `registrations` | 1:N | 회원 한 명은 여러 신청을 합니다 (같은 회차 재신청 포함). |
| `purchase_tb` | `registrations` | 1:1 | 신청 한 건은 참가비 결제 한 건과 연결됩니다. |
| `registrations` | `registration_history` | 1:N | 신청 한 건에 상태 변경 이력이 여러 건 쌓입니다. |
| `registrations` | `attendances` | 1:1 | 신청 한 건에 출석 기록은 한 건입니다. |
| `event_sessions` | `community_members` / `community_messages` | 1:N | 회차마다 커뮤니티 참여자와 메시지가 있습니다. |
| `event_sessions` | `community_notices` | 1:1 | 회차 커뮤니티 공지는 한 건입니다. |
| `event_sessions` | `event_review` | 1:N | 회차 하나에 여러 후기가 달립니다. |
| `event_review` | `event_review_like` | 1:N | 후기 하나에 여러 좋아요가 있습니다 (회원당 1회). |
| `event_sessions` | `event_cancels` | 1:N | 회차 하나에 취소 신청이 여러 번 있을 수 있습니다 (`PENDING`은 동시에 1건). |
| `event_sessions` | `deposit_tb` | 1:1 | 회차 하나에 보증금 한 건입니다. |
| `deposit_tb` | `refund_tb` | 1:1 | 보증금 한 건에 기업 환불 한 건입니다. |
| `purchase_tb` | `refund_tb` | 1:N | 참가비 결제에 환불 기록이 연결됩니다 (정상 흐름은 1건). |
| `users` / `company_tb` | `payment_tb` | 1:N | 회원·기업은 여러 번 충전합니다. |
| `company_tb` | `company_review_history` | 1:N | 기업 하나에 심사 이력이 여러 건 쌓입니다. |
| `users`(관리자) | `company_review_history` | 1:N | 관리자 한 명이 여러 기업을 심사합니다. |

### 4.1 ERD

#### 4.1.1 행사·신청 중심 ERD

```mermaid
flowchart LR
    users["users<br/>회원<br/><br/>id : 회원 ID<br/>email_normalized : 이메일<br/>password_hash : 비밀번호 해시<br/>display_name : 닉네임<br/>role : 권한<br/>point : 포인트<br/>status : 계정 상태"]

    company["company_tb<br/>기업<br/><br/>id : 기업 ID<br/>email : 이메일<br/>business_number : 사업자번호<br/>status : 심사 상태<br/>business_verification_status : 진위 확인<br/>point : 포인트"]

    category["event_category_tb<br/>카테고리<br/><br/>id : 카테고리 ID<br/>name : 이름"]

    events["events<br/>행사<br/><br/>id : 행사 ID<br/>company_id : 기업 ID<br/>category_id : 카테고리 ID<br/>title : 제목<br/>address : 주소<br/>status : 행사 상태<br/>published_at : 공개 일시"]

    files["event_files<br/>대표 이미지<br/><br/>id : 파일 ID<br/>event_id : 행사 ID<br/>storage_key : 저장 키"]

    sessions["event_sessions<br/>회차<br/><br/>id : 회차 ID<br/>event_id : 행사 ID<br/>starts_at / ends_at : 일정<br/>apply_start_at / apply_end_at : 모집 기간<br/>capacity : 정원<br/>occupied_count : 점유 좌석<br/>next_reception_number : 다음 접수 번호<br/>fee : 참가비<br/>status : 회차 상태"]

    regs["registrations<br/>참가 신청<br/><br/>id : 신청 ID<br/>user_id : 회원 ID<br/>event_session_id : 회차 ID<br/>purchase_id : 결제 ID<br/>reception_number : 접수 번호<br/>status : 신청 상태"]

    hist["registration_history<br/>신청 이력<br/><br/>id : 이력 ID<br/>registration_id : 신청 ID<br/>changed_status : 변경 상태<br/>processed_by_user_id : 처리 회원<br/>reason : 사유"]

    att["attendances<br/>출석<br/><br/>id : 출석 ID<br/>registration_id : 신청 ID<br/>checked_by : 확인 기업 ID<br/>attended_at : 출석 시각"]

    fav["event_favorites<br/>관심 행사<br/><br/>id : 관심 ID<br/>user_id : 회원 ID<br/>event_id : 행사 ID"]

    review["event_review<br/>후기<br/><br/>id : 후기 ID<br/>event_session_id : 회차 ID<br/>user_id : 작성자 ID<br/>content : 내용<br/>like_count : 좋아요 수"]

    rlike["event_review_like<br/>후기 좋아요<br/><br/>id : 좋아요 ID<br/>event_review_id : 후기 ID<br/>user_id : 회원 ID"]

    cancel["event_cancels<br/>회차 취소 신청<br/><br/>id : 취소 ID<br/>event_session_id : 회차 ID<br/>reason : 사유<br/>status : 처리 상태"]

    company -->|"1 : N"| events
    category -->|"1 : N"| events
    events -->|"1 : 1"| files
    events -->|"1 : N"| sessions
    users -->|"1 : N"| fav
    events -->|"1 : N"| fav
    users -->|"1 : N"| regs
    sessions -->|"1 : N"| regs
    regs -->|"1 : N"| hist
    regs -->|"1 : 1"| att
    sessions -->|"1 : N"| review
    users -->|"1 : N"| review
    review -->|"1 : N"| rlike
    users -->|"1 : N"| rlike
    sessions -->|"1 : N"| cancel
```

#### 4.1.2 포인트·커뮤니티·심사 ERD

```mermaid
flowchart LR
    users["users<br/>회원<br/><br/>id : 회원 ID<br/>point : 포인트"]

    company["company_tb<br/>기업<br/><br/>id : 기업 ID<br/>point : 포인트<br/>status : 심사 상태"]

    sessions["event_sessions<br/>회차<br/><br/>id : 회차 ID<br/>fee : 참가비<br/>status : 회차 상태"]

    regs["registrations<br/>참가 신청<br/><br/>id : 신청 ID<br/>purchase_id : 결제 ID"]

    payment["payment_tb<br/>포인트 충전<br/><br/>id : 충전 ID<br/>user_id / company_id : 충전 주체<br/>payment_id : 외부 결제 ID<br/>amount : 금액<br/>type_status : 결제 수단<br/>status : 결제 상태"]

    purchase["purchase_tb<br/>참가비 결제<br/><br/>id : 구매 ID<br/>user_id : 회원 ID<br/>company_id : 주최 기업 ID<br/>event_session_id : 회차 ID<br/>price : 결제 금액<br/>status : 결제 상태"]

    deposit["deposit_tb<br/>보증금<br/><br/>id : 보증금 ID<br/>company_id : 기업 ID<br/>event_session_id : 회차 ID<br/>amount : 150,000P<br/>status : 보증금 상태"]

    refund["refund_tb<br/>환불<br/><br/>id : 환불 ID<br/>user_id / company_id : 환불 대상<br/>purchase_id : 구매 ID<br/>deposit_id : 보증금 ID<br/>amount : 환불 금액<br/>status : 환불 상태"]

    member["community_members<br/>커뮤니티 참여자<br/><br/>id : 참여 ID<br/>event_session_id : 회차 ID<br/>user_id : 회원 ID<br/>left_reason : 퇴장 사유"]

    msg["community_messages<br/>커뮤니티 메시지<br/><br/>id : 메시지 ID<br/>event_session_id : 회차 ID<br/>user_id / company_id : 작성자<br/>kind : 종류<br/>content : 내용"]

    notice["community_notices<br/>커뮤니티 공지<br/><br/>id : 공지 ID<br/>event_session_id : 회차 ID<br/>company_id : 기업 ID<br/>content : 내용"]

    crh["company_review_history<br/>기업 심사 이력<br/><br/>id : 이력 ID<br/>company_id : 기업 ID<br/>reviewer_id : 관리자 ID<br/>from_status → to_status"]

    users -->|"1 : N"| payment
    company -->|"1 : N"| payment
    users -->|"1 : N"| purchase
    sessions -->|"1 : N"| purchase
    purchase -->|"1 : 1"| regs
    company -->|"1 : N"| deposit
    sessions -->|"1 : 1"| deposit
    purchase -->|"1 : N"| refund
    deposit -->|"1 : 1"| refund
    sessions -->|"1 : N"| member
    users -->|"1 : N"| member
    sessions -->|"1 : N"| msg
    sessions -->|"1 : 1"| notice
    company -->|"1 : N"| notice
    company -->|"1 : N"| crh
    users -->|"1 : N"| crh
```

---

## 5. 키와 제약조건

### 5.1 기본 키

21개 테이블 모두 `BIGINT AUTO_INCREMENT`(JPA `GenerationType.IDENTITY`) 기본 키 `id`를 사용합니다. 이메일·사업자번호·외부 결제 ID는 업무 키이므로 UNIQUE로만 보장하고 관계 연결에는 쓰지 않습니다.

### 5.2 외래 키

JPA가 생성하는 외래 키에는 `ON DELETE` 옵션이 없으므로 MySQL 기본 동작(`RESTRICT` / `NO ACTION`)이 적용됩니다. 즉, **참조되는 부모 행은 물리 삭제할 수 없습니다.**

| 외래 키 | 참조 대상 | 삭제 정책 | 설명 |
| --- | --- | --- | --- |
| `events.company_id` | `company_tb.id` | `RESTRICT` | 행사가 있는 기업의 삭제를 막습니다. |
| `events.category_id` | `event_category_tb.id` | `RESTRICT` | 사용 중인 카테고리의 삭제를 막습니다. |
| `event_sessions.event_id` | `events.id` | `RESTRICT` | 회차가 있는 행사의 삭제를 막습니다. |
| `event_files.event_id` | `events.id` | `RESTRICT` | 대표 이미지가 있는 행사의 삭제를 막습니다. |
| `event_favorites.user_id` / `event_id` | `users.id` / `events.id` | `RESTRICT` | 관심 등록된 회원·행사의 삭제를 막습니다. |
| `event_review.event_session_id` / `user_id` | `event_sessions.id` / `users.id` | `RESTRICT` | 후기가 있는 회차·회원의 삭제를 막습니다. |
| `event_review_like.event_review_id` / `user_id` | `event_review.id` / `users.id` | `RESTRICT` | 좋아요가 있는 후기의 삭제를 막습니다. |
| `event_cancels.event_session_id` | `event_sessions.id` | `RESTRICT` | 취소 신청 이력이 있는 회차의 삭제를 막습니다. |
| `registrations.user_id` / `event_session_id` | `users.id` / `event_sessions.id` | `RESTRICT` | 신청이 있는 회원·회차의 삭제를 막습니다. |
| `registrations.purchase_id` | `purchase_tb.id` | `RESTRICT` | 신청과 연결된 결제의 삭제를 막습니다. |
| `registration_history.registration_id` | `registrations.id` | `RESTRICT` | 이력이 있는 신청의 삭제를 막습니다. |
| `registration_history.processed_by_user_id` | `users.id` | `RESTRICT` | 처리자 회원의 삭제를 막습니다. |
| `attendances.registration_id` | `registrations.id` | `RESTRICT` | 출석이 있는 신청의 삭제를 막습니다. |
| `community_members.event_session_id` / `user_id` | `event_sessions.id` / `users.id` | `RESTRICT` | 커뮤니티 참여 기록 보존 |
| `community_messages.event_session_id` / `user_id` / `company_id` | 각 부모 | `RESTRICT` | 메시지 작성자·회차 보존 |
| `community_notices.event_session_id` / `company_id` | 각 부모 | `RESTRICT` | 공지 작성 기업·회차 보존 |
| `payment_tb.user_id` / `company_id` | `users.id` / `company_tb.id` | `RESTRICT` | 충전 내역 보존 |
| `purchase_tb.user_id` / `company_id` / `event_session_id` | 각 부모 | `RESTRICT` | 결제 내역 보존 |
| `deposit_tb.company_id` / `event_session_id` | 각 부모 | `RESTRICT` | 보증금 내역 보존 |
| `refund_tb.user_id` / `company_id` / `purchase_id` / `deposit_id` | 각 부모 | `RESTRICT` | 환불 내역 보존 |
| `company_review_history.company_id` / `reviewer_id` | `company_tb.id` / `users.id` | `RESTRICT` | 심사 이력 보존 |

> 회차 물리 삭제(`deleteIfNoRegistrationHistory`)는 신청 이력이 없을 때만 실행하므로 FK 제약과 충돌하지 않습니다.

### 5.3 UNIQUE 제약조건

| 대상 | 컬럼 | 보장하는 규칙 |
| --- | --- | --- |
| `users` | `email_normalized` | 이메일 중복 가입 방지 |
| `users` | `display_name` | 닉네임 중복 방지 |
| `company_tb` | `email` | 기업 이메일 중복 가입 방지 |
| `company_tb` | `business_number` | 같은 사업자번호로 중복 가입 방지 |
| `event_files` | `event_id` | 행사당 대표 이미지 1건 |
| `event_favorites` | `(user_id, event_id)` | 같은 행사 중복 관심 방지 |
| `event_review_like` | `(event_review_id, user_id)` | 같은 후기 중복 좋아요 방지 |
| `registrations` | `purchase_id` | 결제 한 건은 신청 한 건에만 연결 |
| `attendances` | `registration_id` | 신청당 출석 1건 |
| `community_members` | `(event_session_id, user_id)` | 회차당 참여 행 1건 |
| `community_notices` | `event_session_id` | 회차당 공지 1건 |
| `payment_tb` | `payment_id` | 같은 외부 결제의 중복 충전 방지 |
| `deposit_tb` | `event_session_id` | 회차당 보증금 1건 |
| `refund_tb` | `deposit_id` | 보증금당 기업 환불 1건 |

### 5.4 애플리케이션에서 검사할 조건

DB 제약조건만으로 표현하기 어렵거나 로그인 정보가 필요한 규칙은 Java(Service·Interceptor)에서 검사합니다.

- 로그인 여부와 계정 상태 (`users.status = 'ACTIVE'`, 기업 `REJECTED`·`SUSPENDED` 로그인 차단)
- 권한: `/admin/**`, `/categories/**`, `/events/approve/**`, `/events/feedback/*`, `/events/cancel/**` → 관리자, `/company/**` → 기업
- 소유권: 자기 행사·회차만 수정·취소, 자기 신청만 취소, 자기 회차 신청만 거절
- 기업 `APPROVED` 상태에서만 행사 등록·보증금 결제
- 같은 회차 진행 중 신청 중복 (`CONFIRMED`, `PENDING`, `WAITING`)
- 정원 대비 확정·대기 판단, 접수 번호 발급, 대기자 승격 순서
- 모집 기간·회차 시작 전 여부, 출석 가능 시간(시작 30분 전 – 종료)
- 포인트 잔액 부족 여부
- 날짜별 환불 금액 계산 (`RefundPolicy`)
- 회차당 `PENDING` 취소 신청 1건
- `community_messages`의 작성자(회원·기업) 중 하나만 존재
- 모든 상태값의 변경 가능 여부 (11장)

---

## 6. 인덱스 설계

| 인덱스 | 컬럼 | 목적 | 적용 |
| --- | --- | --- | --- |
| UNIQUE `email_normalized` | `users(email_normalized)` | 로그인 조회, 중복 가입 방지 | 적용 |
| UNIQUE `display_name` | `users(display_name)` | 닉네임 중복 확인 | 적용 |
| UNIQUE `email` | `company_tb(email)` | 기업 로그인 조회 | 적용 |
| UNIQUE `business_number` | `company_tb(business_number)` | 사업자번호 중복 확인 | 적용 |
| `uk_event_file_event_id` | `event_files(event_id)` | 행사 대표 이미지 조회 | 적용 |
| `uk_event_favorite_user_event` | `event_favorites(user_id, event_id)` | 관심 여부 조회, 중복 방지 | 적용 |
| UNIQUE | `event_review_like(event_review_id, user_id)` | 좋아요 여부 조회, 중복 방지 | 적용 |
| `uk_community_member_session_user` | `community_members(event_session_id, user_id)` | 참여 여부 조회 | 적용 |
| `uk_community_notice_session` | `community_notices(event_session_id)` | 회차 공지 조회 | 적용 |
| `idx_community_message_session_id` | `community_messages(event_session_id, id)` | 회차 채팅 순서 조회·이어 받기 | 적용 |
| UNIQUE `payment_id` | `payment_tb(payment_id)` | 결제 완료 콜백 조회·잠금 | 적용 |
| UNIQUE `event_session_id` | `deposit_tb(event_session_id)` | 회차 보증금 조회 | 적용 |
| UNIQUE `deposit_id` | `refund_tb(deposit_id)` | 보증금 환불 조회 | 적용 |
| FK 자동 인덱스 | 모든 FK 컬럼 | MySQL InnoDB가 FK마다 자동 생성 — 회원별 신청, 회차별 신청 등 조회 | 자동 |
| (권장) `idx_registrations_session_status` | `registrations(event_session_id, status, reception_number)` | 대기자 승격 순서 조회, 회차별 신청 목록 | 미적용 |
| (권장) `idx_events_status` | `events(status)` | 공개 행사 목록, 관리자 심사 목록 | 미적용 |
| (권장) `idx_event_sessions_status_time` | `event_sessions(status, starts_at, ends_at)` | 스케줄러의 시작·종료 회차 조회 | 미적용 |

- `UNIQUE` 제약조건은 인덱스를 함께 만들므로 같은 컬럼에 일반 인덱스를 중복 생성하지 않습니다.
- (권장) 항목은 현재 엔티티에 없는 인덱스입니다. 데이터가 늘어날 때 추가를 검토합니다.

---

## 7. 트랜잭션 및 동시성 제어

모든 쓰기 서비스는 `@Transactional`로 감싸고, 정원·포인트처럼 여러 요청이 동시에 바꾸는 행은 **비관적 쓰기 잠금(`PESSIMISTIC_WRITE` = `SELECT … FOR UPDATE`)** 으로 잠근 뒤 최신 값을 다시 확인합니다.

| 잠금 메서드 | 잠금 대상 | 사용하는 곳 |
| --- | --- | --- |
| `EventSessionRepository.findByIdForUpdate` | `event_sessions` 행 (행사 join fetch) | 신청, 취소, 거절, 회차 수정, 회차 시작·종료, 보증금 결제, 출석 |
| `UserRepository.LockFindById` | `users` 행 | 신청(포인트 차감), 환불, 충전 완료 |
| `CompanyRepository.LockFindById` | `company_tb` 행 | 보증금 결제, 충전 완료, 기업 심사 |
| `PaymentRepository.LockFindByPaymentId` | `payment_tb` 행 | 결제 완료 콜백 |

### 7.1 참가 신청 (`RegistrationPurchaseService`)

신청 검증 → 포인트 결제 → 신청 저장을 하나의 트랜잭션에서 처리합니다.

```text
트랜잭션 시작
→ ① prepareApply
   → 개인 회원인지 확인
   → event_sessions 행 잠금 (FOR UPDATE)
   → 행사 PUBLISHED · 회차 SCHEDULED · 모집 기간 · 시작 전 확인
   → users 행 잠금 (FOR UPDATE) → ACTIVE 확인
   → 같은 회차 진행 중 신청 중복 확인
→ ② PurchaseService.pay
   → 포인트 잔액 확인 → users.point 차감 → purchase_tb INSERT (PURCHASED, price 저장)
→ ③ completeApply
   → occupied_count < capacity 이면 좌석 점유 + CONFIRMED, 아니면 WAITING
   → next_reception_number 발급 후 1 증가
   → registrations INSERT (purchase_id 연결)
   → registration_history INSERT ('참가 신청')
   → 신청 상태 변경 이벤트 발행 (CONFIRMED → 커뮤니티 입장)
→ Commit
```

회차 행을 잠그는 SQL은 다음과 같습니다.

```sql
SELECT s.*, e.*
FROM event_sessions s
JOIN events e ON e.id = s.event_id
WHERE s.id = ?
FOR UPDATE;
```

잠금 후 회원 행을 잠그고 중복 신청을 확인합니다.

```sql
SELECT * FROM users WHERE id = ? FOR UPDATE;

SELECT COUNT(*) > 0
FROM registrations
WHERE user_id = ?
  AND event_session_id = ?
  AND status IN ('CONFIRMED', 'PENDING', 'WAITING');
```

#### 잠금 대상 선정 이유

새 신청은 아직 행이 없으므로 신청 행을 미리 잠글 수 없습니다. 대신 항상 존재하고 정원(`occupied_count`)과 접수 번호(`next_reception_number`)를 들고 있는 **회차 행**을 먼저 잠그면, 같은 회차에 대한 신청이 한 줄로 처리됩니다. 앞 요청이 Commit된 뒤 다음 요청이 최신 점유 수를 다시 읽으므로 정원을 넘는 확정이나 같은 접수 번호가 생기지 않습니다.

회원 행은 포인트 잔액을 차감하기 때문에 잠급니다. 같은 회원이 서로 다른 회차에 동시에 신청해도 잔액이 음수가 되지 않습니다. 서로 다른 회차는 다른 행을 잠그므로 동시에 신청할 수 있습니다.

#### 잠금 처리 규칙

- 잠금 순서는 항상 **회차 → 회원(또는 기업)** 입니다. 순서를 지켜 교착 상태를 피합니다.
- 잠금을 얻은 뒤에 상태·정원·중복을 판단합니다. 잠금 전에 읽은 값으로 판단하지 않습니다.
- 검증(①)에서 실패하면 결제(②)가 실행되지 않아 포인트가 차감되지 않습니다.
- ②·③ 중 예외가 나면 전체를 롤백하므로 포인트 차감과 신청 저장은 함께 성공하거나 함께 취소됩니다.
- 잠금은 트랜잭션이 끝날 때(Commit·Rollback) 풀립니다. 트랜잭션 안에서 외부 API를 호출하지 않습니다.

### 7.2 본인 취소·기업 거절과 환불, 대기자 승격

```text
트랜잭션 시작
→ 신청 조회 + event_sessions 행 잠금 (findRegistrationWithSessionLock)
→ 권한 확인 (본인 신청 / 자기 회차의 주최 기업)
→ 취소 가능 여부 확인 (본인 취소·기업 거절 모두 회차 시작 전까지, 회차 취소 검토 중이면 본인 취소 불가)
→ 변경 전 상태 기억 → CANCELLED 또는 REJECTED로 변경
→ registration_history INSERT ('본인 취소' / '주최자 거절 (companyId=…)')
→ 상태 변경 이벤트 (확정이었다면 커뮤니티 퇴장)
→ RefundService: users 행 잠금 → 환불 금액 계산 → users.point 증가
                 → purchase_tb REFUNDED → refund_tb INSERT (REFUND)
→ 확정 좌석이었다면 occupied_count 감소 → 가장 앞 접수 번호 WAITING 승격
   → registration_history INSERT ('선행 대기자 승격', 처리자 NULL)
→ Commit
```

다음 상황에서는 전체 작업을 롤백합니다.

- 신청이 없거나, 다른 회원의 신청을 취소하려는 경우
- 다른 기업 회차의 신청을 거절하려는 경우
- 이미 `CANCELLED`·`REJECTED`인 신청인 경우
- 회차가 이미 시작된 뒤 취소·거절하려는 경우
- 회차 취소 신청이 검토 중(`PENDING`)인데 본인 취소하려는 경우
- 환불 처리(포인트 반환, 환불 기록) 중 오류가 난 경우

회차 행을 먼저 잠그므로, 같은 회차에서 취소·승격·신규 신청이 동시에 일어나도 승격 대상과 좌석 수가 최신 상태로 계산됩니다.

### 7.3 기업 보증금 결제 (`DepositService.payDeposit`)

```text
트랜잭션 시작
→ event_sessions 행 잠금 (FOR UPDATE)
→ 자기 회차인지, 이미 납부한 회차인지 확인
→ 행사 PAID_READY + 회차 SCHEDULED 확인
→ company_tb 행 잠금 (FOR UPDATE) → APPROVED 확인
→ company_tb.point 150,000 차감 → deposit_tb INSERT (PAID)
→ 같은 행사에 미납 회차가 0건이면 events.status = PUBLISHED, published_at 기록
→ Commit
```

`deposit_tb.event_session_id` UNIQUE가 같은 회차의 이중 납부를 DB에서 한 번 더 막습니다.

### 7.4 포인트 충전 완료 (`PaymentService.complete`)

```text
트랜잭션 시작
→ payment_tb 행 잠금 (payment_id 기준, FOR UPDATE)
→ READY 상태인지, 금액이 외부 결제 조회 결과와 같은지 확인
→ 회원 충전이면 users 행 잠금, 기업 충전이면 company_tb 행 잠금
→ point 증가 → payment_tb PAID, paid_at 기록
→ Commit
```

같은 `payment_id`로 완료 요청이 두 번 와도, 두 번째 요청은 잠금 해제 후 `PAID` 상태를 보고 실패합니다.

### 7.5 출석 (`AttendanceService.check`)

출석 저장 직전에 회차 행을 잠그고 같은 신청의 출석 여부를 다시 확인합니다. `attendances.registration_id` UNIQUE가 중복 출석을 최종적으로 막습니다.

### 7.6 회차 취소 승인 (`EventCancelService.approve`)

```text
트랜잭션 시작
→ event_cancels 조회 → PENDING 확인
→ event_sessions.status = CANCELLED
→ RefundService.pointBackUser: 진행 중 신청 회원에게 참가비 전액 반환 + refund_tb INSERT
→ RegistrationService.cancelAllBySession: 신청 일괄 취소 + 이력 + 커뮤니티 퇴장
→ RefundService.refundCompany: 취소 신청일 기준 보증금 환불 금액 계산 → company_tb.point 증가
                               → refund_tb REFUND, deposit_tb REFUNDED
→ event_cancels.status = APPROVED
→ Commit
```

- 참가자 환불은 신청 일괄 취소보다 **먼저** 실행해야 합니다 (진행 중 신청을 기준으로 환불 대상을 찾기 때문).
- 이 흐름은 `event_cancels` 행을 잠그지 않습니다. 관리자 두 명이 동시에 승인하면 중복 처리될 수 있으므로 잠금 추가를 검토합니다 (→ 12장 확인 항목).

### 7.7 스케줄러

| 스케줄러 | 주기 | 처리 |
| --- | --- | --- |
| 회차 시작 예약 | 보증금 납부 시 1회 (메모리 예약) | 시작 시각에 회차 행을 잠그고 `SCHEDULED → IN_PROGRESS` (재시작 시 예약 사라짐, 통합 테스트 #12) |
| `EventSessionScheduler` | `0 0 */4 * * *` | 종료된 회차 행을 잠그고 `IN_PROGRESS → COMPLETED`, 보증금 `RETURN` 반환 |
| 커뮤니티 종료 | `0 0 0 * * *` | 종료일이 지난 회차 커뮤니티 참여자를 `CLOSED`로 퇴장 |
| 커뮤니티 종료 안내 | `0 0 11 * * *` | 종료일 당일 커뮤니티에 종료 안내 |
| 번역 작업자 (`TranslationScheduler`) | 5초마다 (`GEMINI_POLL_INTERVAL`), 기본 꺼짐 | `translation_job`을 점유(lease)해 Gemini 호출, 결과 저장. 분당 5회·하루 100회 제한, 실패 시 최대 2회 재시도 |

---

## 8. DDL 초안

다음 SQL은 현재 JPA 엔티티를 MySQL 8.0에서 자동 생성했을 때와 같은 구조를 사람이 읽기 쉽게 정리한 초안입니다. 실제 개발 환경은 JPA `ddl-auto`가 스키마를 만듭니다.

```sql
CREATE DATABASE event_platform DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;

USE event_platform;

-- 01 회원
CREATE TABLE users (
    id                BIGINT        NOT NULL AUTO_INCREMENT COMMENT '회원 고유번호'
  , email_normalized  VARCHAR(255)  NOT NULL                COMMENT '정규화 이메일'
  , password_hash     VARCHAR(255)  NOT NULL                COMMENT 'BCrypt 해시'
  , display_name      VARCHAR(100)  NOT NULL                COMMENT '닉네임'
  , role              ENUM('MEMBER','ADMIN') NOT NULL       COMMENT '권한'
  , point             INT           NOT NULL                COMMENT '포인트 잔액'
  , status            ENUM('ACTIVE','SUSPENDED','WITHDRAWN') NOT NULL COMMENT '계정 상태'
  , preferred_locale  VARCHAR(10)                           COMMENT '선호 언어'
  , email_verified_at DATETIME(6)                           COMMENT '이메일 인증 시각'
  , withdrawn_at      DATETIME(6)                           COMMENT '탈퇴 시각'
  , created_at        DATETIME(6)   NOT NULL                COMMENT '가입 일시'
  , PRIMARY KEY (id)
  , UNIQUE KEY uk_users_email (email_normalized)
  , UNIQUE KEY uk_users_display_name (display_name)
);

-- 02 기업
CREATE TABLE company_tb (
    id                             BIGINT       NOT NULL AUTO_INCREMENT
  , name                           VARCHAR(50)  NOT NULL
  , email                          VARCHAR(255) NOT NULL
  , password                       VARCHAR(255) NOT NULL
  , business_number                VARCHAR(10)  NOT NULL
  , representative_name            VARCHAR(50)  NOT NULL
  , opened_on                      DATE         NOT NULL
  , address                        VARCHAR(255) NOT NULL
  , business_certificate_file_name VARCHAR(255)
  , contact_person_name            VARCHAR(20)  NOT NULL
  , contact_person_phone           VARCHAR(13)  NOT NULL
  , status                         ENUM('PENDING','APPROVED','REJECTED','FEEDBACK_NEEDED','SUSPENDED') NOT NULL
  , point                          INT          NOT NULL
  , created_at                     DATETIME(6)  NOT NULL
  , business_verification_status   ENUM('NOT_CHECKED','MATCHED','MISMATCHED','ERROR') NOT NULL
  , email_verified_at              DATETIME(6)
  , review_feedback                TEXT
  , PRIMARY KEY (id)
  , UNIQUE KEY uk_company_email (email)
  , UNIQUE KEY uk_company_business_number (business_number)
);

CREATE TABLE company_review_history (
    id          BIGINT      NOT NULL AUTO_INCREMENT
  , company_id  BIGINT      NOT NULL
  , reviewer_id BIGINT      NOT NULL
  , from_status ENUM('PENDING','APPROVED','REJECTED','FEEDBACK_NEEDED','SUSPENDED') NOT NULL
  , to_status   ENUM('PENDING','APPROVED','REJECTED','FEEDBACK_NEEDED','SUSPENDED') NOT NULL
  , feedback    TEXT
  , created_at  DATETIME(6) NOT NULL
  , PRIMARY KEY (id)
  , CONSTRAINT fk_crh_company  FOREIGN KEY (company_id)  REFERENCES company_tb (id)
  , CONSTRAINT fk_crh_reviewer FOREIGN KEY (reviewer_id) REFERENCES users (id)
);

-- 03 행사
CREATE TABLE event_category_tb (
    id   BIGINT       NOT NULL AUTO_INCREMENT
  , name VARCHAR(100) NOT NULL
  , PRIMARY KEY (id)
);

CREATE TABLE events (
    id                  BIGINT        NOT NULL AUTO_INCREMENT
  , company_id          BIGINT        NOT NULL
  , category_id         BIGINT        NOT NULL
  , address             VARCHAR(300)  NOT NULL
  , postal_code         VARCHAR(5)
  , place_name          VARCHAR(200)
  , title               VARCHAR(255)  NOT NULL
  , summary             VARCHAR(255)  NOT NULL
  , status              ENUM('PENDING_REVIEW','FEEDBACK_REQUIRED','PUBLISHED','PAID_READY','COMPLETED','CANCELLED') NOT NULL
  , description         VARCHAR(255)  NOT NULL
  , published_at        DATETIME(6)
  , cancelled_at        DATETIME(6)
  , cancellation_reason VARCHAR(255)
  , feedback_message    VARCHAR(1000)
  , created_at          DATETIME(6)   NOT NULL
  , PRIMARY KEY (id)
  , CONSTRAINT fk_events_company  FOREIGN KEY (company_id)  REFERENCES company_tb (id)
  , CONSTRAINT fk_events_category FOREIGN KEY (category_id) REFERENCES event_category_tb (id)
);

CREATE TABLE event_sessions (
    id                         BIGINT       NOT NULL AUTO_INCREMENT
  , event_id                   BIGINT       NOT NULL
  , name                       VARCHAR(255) NOT NULL
  , capacity                   INT          NOT NULL
  , starts_at                  DATETIME(6)  NOT NULL
  , ends_at                    DATETIME(6)  NOT NULL
  , apply_start_at             DATETIME(6)  NOT NULL
  , apply_end_at               DATETIME(6)  NOT NULL
  , occupied_count             INT          NOT NULL
  , next_reception_number      INT          NOT NULL
  , hold_duration_seconds      INT          NOT NULL
  , pricing_type               VARCHAR(255) NOT NULL
  , fee                        INT          NOT NULL
  , reservation_deposit_points INT          NOT NULL
  , minimum_participants       INT          NOT NULL
  , minimum_check_at           DATETIME(6)  NOT NULL
  , status                     ENUM('SCHEDULED','IN_PROGRESS','COMPLETED','CANCELLED') NOT NULL
  , created_at                 DATETIME(6)  NOT NULL
  , PRIMARY KEY (id)
  , CONSTRAINT fk_sessions_event FOREIGN KEY (event_id) REFERENCES events (id)
);

CREATE TABLE event_files (
    id          BIGINT       NOT NULL AUTO_INCREMENT
  , event_id    BIGINT       NOT NULL
  , storage_key VARCHAR(255) NOT NULL
  , PRIMARY KEY (id)
  , UNIQUE KEY uk_event_file_event_id (event_id)
  , CONSTRAINT fk_files_event FOREIGN KEY (event_id) REFERENCES events (id)
);

CREATE TABLE event_cancels (
    id               BIGINT       NOT NULL AUTO_INCREMENT
  , event_session_id BIGINT       NOT NULL
  , reason           VARCHAR(255) NOT NULL
  , status           ENUM('PENDING','APPROVED','REJECTED') NOT NULL
  , created_at       DATETIME(6)  NOT NULL
  , PRIMARY KEY (id)
  , CONSTRAINT fk_cancels_session FOREIGN KEY (event_session_id) REFERENCES event_sessions (id)
);

CREATE TABLE event_favorites (
    id         BIGINT      NOT NULL AUTO_INCREMENT
  , user_id    BIGINT      NOT NULL
  , event_id   BIGINT      NOT NULL
  , created_at DATETIME(6)
  , PRIMARY KEY (id)
  , UNIQUE KEY uk_event_favorite_user_event (user_id, event_id)
  , CONSTRAINT fk_fav_user  FOREIGN KEY (user_id)  REFERENCES users (id)
  , CONSTRAINT fk_fav_event FOREIGN KEY (event_id) REFERENCES events (id)
);

CREATE TABLE event_review (
    id               BIGINT       NOT NULL AUTO_INCREMENT
  , event_session_id BIGINT       NOT NULL
  , user_id          BIGINT       NOT NULL
  , content          VARCHAR(255) NOT NULL
  , like_count       INT          NOT NULL
  , created_at       DATETIME(6)  NOT NULL
  , PRIMARY KEY (id)
  , CONSTRAINT fk_review_session FOREIGN KEY (event_session_id) REFERENCES event_sessions (id)
  , CONSTRAINT fk_review_user    FOREIGN KEY (user_id)          REFERENCES users (id)
);

CREATE TABLE event_review_like (
    id              BIGINT NOT NULL AUTO_INCREMENT
  , event_review_id BIGINT NOT NULL
  , user_id         BIGINT NOT NULL
  , PRIMARY KEY (id)
  , UNIQUE KEY uk_review_like_review_user (event_review_id, user_id)
  , CONSTRAINT fk_rlike_review FOREIGN KEY (event_review_id) REFERENCES event_review (id)
  , CONSTRAINT fk_rlike_user   FOREIGN KEY (user_id)         REFERENCES users (id)
);

-- 04 포인트 (registrations가 purchase_tb를 참조하므로 먼저 생성)
CREATE TABLE payment_tb (
    id          BIGINT       NOT NULL AUTO_INCREMENT
  , user_id     BIGINT
  , company_id  BIGINT
  , status      ENUM('READY','PAID','CANCELED') NOT NULL
  , amount      INT          NOT NULL
  , paid_at     DATETIME(6)
  , payment_id  VARCHAR(255) NOT NULL
  , type_status ENUM('NAVER','KAKAO') NOT NULL
  , PRIMARY KEY (id)
  , UNIQUE KEY uk_payment_payment_id (payment_id)
  , CONSTRAINT fk_payment_user    FOREIGN KEY (user_id)    REFERENCES users (id)
  , CONSTRAINT fk_payment_company FOREIGN KEY (company_id) REFERENCES company_tb (id)
);

CREATE TABLE purchase_tb (
    id               BIGINT      NOT NULL AUTO_INCREMENT
  , user_id          BIGINT
  , company_id       BIGINT
  , event_session_id BIGINT      NOT NULL
  , purchased_at     DATETIME(6)
  , status           ENUM('PURCHASED','REFUNDED') NOT NULL
  , price            INT
  , PRIMARY KEY (id)
  , CONSTRAINT fk_purchase_user    FOREIGN KEY (user_id)          REFERENCES users (id)
  , CONSTRAINT fk_purchase_company FOREIGN KEY (company_id)       REFERENCES company_tb (id)
  , CONSTRAINT fk_purchase_session FOREIGN KEY (event_session_id) REFERENCES event_sessions (id)
);

CREATE TABLE deposit_tb (
    id               BIGINT      NOT NULL AUTO_INCREMENT
  , status           ENUM('READY','PAID','RETURN','REFUNDED') NOT NULL
  , company_id       BIGINT      NOT NULL
  , event_session_id BIGINT      NOT NULL
  , paid_at          DATETIME(6)
  , amount           INT         NOT NULL
  , PRIMARY KEY (id)
  , UNIQUE KEY uk_deposit_session (event_session_id)
  , CONSTRAINT fk_deposit_company FOREIGN KEY (company_id)       REFERENCES company_tb (id)
  , CONSTRAINT fk_deposit_session FOREIGN KEY (event_session_id) REFERENCES event_sessions (id)
);

-- 05 신청·출석
CREATE TABLE registrations (
    id               BIGINT      NOT NULL AUTO_INCREMENT
  , user_id          BIGINT      NOT NULL
  , event_session_id BIGINT      NOT NULL
  , status           ENUM('CONFIRMED','PENDING','WAITING','CANCELLED','REJECTED') NOT NULL
  , reception_number INT         NOT NULL
  , created_at       DATETIME(6)
  , updated_at       DATETIME(6)
  , purchase_id      BIGINT
  , PRIMARY KEY (id)
  , UNIQUE KEY uk_registration_purchase (purchase_id)
  , CONSTRAINT fk_reg_user     FOREIGN KEY (user_id)          REFERENCES users (id)
  , CONSTRAINT fk_reg_session  FOREIGN KEY (event_session_id) REFERENCES event_sessions (id)
  , CONSTRAINT fk_reg_purchase FOREIGN KEY (purchase_id)      REFERENCES purchase_tb (id)
);

CREATE TABLE registration_history (
    id                   BIGINT       NOT NULL AUTO_INCREMENT
  , registration_id      BIGINT       NOT NULL
  , changed_status       ENUM('CONFIRMED','PENDING','WAITING','CANCELLED','REJECTED') NOT NULL
  , processed_by_user_id BIGINT
  , reason               VARCHAR(255)
  , created_at           DATETIME(6)  NOT NULL
  , PRIMARY KEY (id)
  , CONSTRAINT fk_rh_registration FOREIGN KEY (registration_id)      REFERENCES registrations (id)
  , CONSTRAINT fk_rh_user         FOREIGN KEY (processed_by_user_id) REFERENCES users (id)
);

CREATE TABLE attendances (
    id              BIGINT      NOT NULL AUTO_INCREMENT
  , registration_id BIGINT      NOT NULL
  , attempt_no      INT         NOT NULL
  , checked_by      BIGINT      NOT NULL COMMENT '확인 기업 ID (FK 없음)'
  , attended_at     DATETIME(6) NOT NULL
  , created_at      DATETIME(6) NOT NULL
  , PRIMARY KEY (id)
  , UNIQUE KEY uk_attendance_registration (registration_id)
  , CONSTRAINT fk_att_registration FOREIGN KEY (registration_id) REFERENCES registrations (id)
);

CREATE TABLE refund_tb (
    id          BIGINT       NOT NULL AUTO_INCREMENT
  , user_id     BIGINT
  , company_id  BIGINT
  , created_at  DATETIME(6)
  , status      ENUM('REJECTED','PENDING','REFUND') NOT NULL
  , purchase_id BIGINT
  , deposit_id  BIGINT
  , reason      VARCHAR(800)
  , amount      INT          NOT NULL
  , PRIMARY KEY (id)
  , UNIQUE KEY uk_refund_deposit (deposit_id)
  , CONSTRAINT fk_refund_user     FOREIGN KEY (user_id)     REFERENCES users (id)
  , CONSTRAINT fk_refund_company  FOREIGN KEY (company_id)  REFERENCES company_tb (id)
  , CONSTRAINT fk_refund_purchase FOREIGN KEY (purchase_id) REFERENCES purchase_tb (id)
  , CONSTRAINT fk_refund_deposit  FOREIGN KEY (deposit_id)  REFERENCES deposit_tb (id)
);

-- 06 커뮤니티
CREATE TABLE community_members (
    id               BIGINT      NOT NULL AUTO_INCREMENT
  , event_session_id BIGINT      NOT NULL
  , user_id          BIGINT      NOT NULL
  , joined_at        DATETIME(6) NOT NULL
  , left_at          DATETIME(6)
  , left_reason      ENUM('CANCELLED','REJECTED','CLOSED','EVENT_CANCELLED')
  , PRIMARY KEY (id)
  , UNIQUE KEY uk_community_member_session_user (event_session_id, user_id)
  , CONSTRAINT fk_cm_session FOREIGN KEY (event_session_id) REFERENCES event_sessions (id)
  , CONSTRAINT fk_cm_user    FOREIGN KEY (user_id)          REFERENCES users (id)
);

CREATE TABLE community_messages (
    id               BIGINT       NOT NULL AUTO_INCREMENT
  , event_session_id BIGINT       NOT NULL
  , user_id          BIGINT
  , company_id       BIGINT
  , kind             ENUM('CHAT','JOIN','LEAVE') NOT NULL
  , content          VARCHAR(500) NOT NULL
  , created_at       DATETIME(6)  NOT NULL
  , PRIMARY KEY (id)
  , INDEX idx_community_message_session_id (event_session_id, id)
  , CONSTRAINT fk_msg_session FOREIGN KEY (event_session_id) REFERENCES event_sessions (id)
  , CONSTRAINT fk_msg_user    FOREIGN KEY (user_id)          REFERENCES users (id)
  , CONSTRAINT fk_msg_company FOREIGN KEY (company_id)       REFERENCES company_tb (id)
);

CREATE TABLE community_notices (
    id               BIGINT       NOT NULL AUTO_INCREMENT
  , event_session_id BIGINT       NOT NULL
  , company_id       BIGINT       NOT NULL
  , content          VARCHAR(500) NOT NULL
  , updated_at       DATETIME(6)  NOT NULL
  , PRIMARY KEY (id)
  , UNIQUE KEY uk_community_notice_session (event_session_id)
  , CONSTRAINT fk_notice_session FOREIGN KEY (event_session_id) REFERENCES event_sessions (id)
  , CONSTRAINT fk_notice_company FOREIGN KEY (company_id)       REFERENCES company_tb (id)
);
```

> 제약조건 이름(`fk_…`, `uk_…`)은 읽기 쉽게 붙인 이름입니다. 엔티티에 이름을 지정한 4개(`uk_event_file_event_id`, `uk_event_favorite_user_event`, `uk_community_member_session_user`, `uk_community_notice_session`)와 인덱스 1개(`idx_community_message_session_id`) 외에는 Hibernate가 임의 이름(`UK…`, `FK…`)을 만듭니다.

## 9. DCL 초안

```sql
CREATE USER 'event_app'@'localhost' IDENTIFIED BY '*********';
GRANT SELECT, INSERT, UPDATE, DELETE, CREATE, ALTER, DROP, INDEX, REFERENCES
    ON `event_platform`.* TO 'event_app'@'localhost';
FLUSH PRIVILEGES;
```

- 비밀번호와 접속 정보는 `.env`(커밋 금지)에만 둡니다.
- `ddl-auto: create`를 쓰는 개발 환경에는 `CREATE`·`DROP`·`ALTER` 권한이 필요합니다. 운영 DB는 스키마를 고정한 뒤 `SELECT, INSERT, UPDATE, DELETE`만 주는 것을 권장합니다.

## 10. 테스트용 DML

> **최종 main 기본 데이터:** 서버가 시작할 때 모든 프로필에서 `db/demo-data.sql`의 테스트 계정 3개(`member@example.test`, `admin@example.test`, `company@example.test`, 비밀번호 `1234`)와 카테고리 4개(전시·공연·축제·체험)를 넣습니다. T-20이 PR `#174`에서 고쳐져 세 계정 모두 로그인할 수 있습니다.
>
> **H2 시연 데이터 (PR `#173`):** `h2` 프로필은 `db/showcase-data.sql`도 함께 실행해, `company@example.test` 기업의 공개 행사 20개(전시·공연·축제·체험, 행사마다 회차 1개·보증금 납부 완료)를 넣습니다. 일정은 처음 넣은 날을 기준으로 계산하고, 다시 실행해도 없는 행만 넣습니다. 포스터 이미지는 `files/5a0ca5e0-…png` 경로만 저장하며, 이미지 파일은 저장소에 포함되어 있지 않습니다.
>
> 아래 `data.sql`은 저장소에 남아 있는 예전 통합 테스트용 시드이며, 필요할 때 직접 실행합니다.

시드 데이터는 저장소의 `src/main/resources/db/local-mysql/data.sql`(MySQL 8 / H2 문법)을 사용합니다. 빈 스키마에서 한 번만 실행하며, ID는 `36001`번부터 사용합니다. 모든 예시 비밀번호는 `1234`(BCrypt)이고 실제 계정·결제·사업자번호가 아닙니다.

| 구분 | 계정 | 용도 |
| --- | --- | --- |
| 관리자 | `seed36.admin@example.test` | 기업·행사 심사, 회원 상태 변경, 취소 승인 |
| 일반 회원 | `seed36.member5@example.test` (그 외 `seed36.member2~` 다수) | 신청·취소·출석·커뮤니티 |
| 승인 기업 | `company1@example.test` | 행사 등록·보증금·참가자 관리 |
| 심사 대상 기업 | `company4@example.test`, `company8@example.test` | 기업 심사 화면 확인 |

<details>
<summary>테스트용 DML 구성과 확인 쿼리 펼치기・접기</summary>

`data.sql`은 15개 테이블에 다음 순서로 데이터를 넣습니다. (커뮤니티·후기·회차 취소 테이블은 시드가 없으며 화면에서 생성합니다.)

```text
01 회원 users              → 관리자 1, 일반 회원 다수 (언어 ko/en/ja/zh-CN 순환)
02 기업 company_tb         → 승인·심사 대기·보완 등 상태별 기업
03 기업 심사 이력           → company_review_history
04 행사 카테고리            → event_category_tb
05 행사 events             → 심사 대기 / 보완 요청 / 결제 대기 / 공개 상태별 행사
06 회차 event_sessions     → 회차 있음(회차별 정원·참가비) / 회차 없음(기본 회차, 정원 2147483647)
07 기업 보증금 deposit_tb   → 공개 행사의 회차만 PAID (결제 대기 행사는 행 없음)
08 충전 payment_tb         → 개인·기업 포인트 충전
09 참가비 결제 purchase_tb
10 신청 registrations      → CONFIRMED / WAITING / CANCELLED / REJECTED / PENDING(호환)
11 신청 이력 registration_history
12 출석 attendances
13 참가비 반환 refund_tb
14 관심 행사 event_favorites
15 대표 이미지 event_files  → 메타데이터만 (파일 실물 없음)
```

시드 적용 후 확인 쿼리:

```sql
-- 1) 회차별 정원과 실제 확정 인원이 맞는지
SELECT s.id, s.capacity, s.occupied_count,
       SUM(r.status = 'CONFIRMED') AS confirmed_cnt,
       SUM(r.status = 'WAITING')   AS waiting_cnt
FROM event_sessions s
LEFT JOIN registrations r ON r.event_session_id = s.id
GROUP BY s.id, s.capacity, s.occupied_count
HAVING s.occupied_count <> confirmed_cnt;   -- 결과가 없어야 정상

-- 2) 같은 회원이 같은 회차에 진행 중 신청을 2건 이상 가지는지
SELECT user_id, event_session_id, COUNT(*) AS cnt
FROM registrations
WHERE status IN ('CONFIRMED', 'PENDING', 'WAITING')
GROUP BY user_id, event_session_id
HAVING COUNT(*) > 1;                        -- 결과가 없어야 정상

-- 3) 공개(PUBLISHED) 행사인데 보증금이 PAID가 아닌 회차
SELECT e.id AS event_id, s.id AS session_id, d.status
FROM events e
JOIN event_sessions s ON s.event_id = e.id
LEFT JOIN deposit_tb d ON d.event_session_id = s.id
WHERE e.status = 'PUBLISHED'
  AND (d.id IS NULL OR d.status NOT IN ('PAID', 'RETURN', 'REFUNDED'));  -- 결과가 없어야 정상

-- 4) 취소·거절 신청 중 참가비가 환불되지 않은 건 (purchase 연결 건만)
SELECT r.id, r.status, p.status AS purchase_status
FROM registrations r
JOIN purchase_tb p ON p.id = r.purchase_id
WHERE r.status IN ('CANCELLED', 'REJECTED')
  AND p.status <> 'REFUNDED';

-- 5) 출석 기록이 확정 신청에만 있는지
SELECT a.id, r.status
FROM attendances a
JOIN registrations r ON r.id = a.registration_id
WHERE r.status <> 'CONFIRMED';              -- 결과가 없어야 정상

-- 6) 회차별 대기 순번 (승격 순서 확인)
SELECT event_session_id, id, reception_number,
       ROW_NUMBER() OVER (PARTITION BY event_session_id ORDER BY reception_number) AS waiting_no
FROM registrations
WHERE status = 'WAITING'
ORDER BY event_session_id, reception_number;
```

> 시드의 포인트 잔액은 화면 확인용 스냅샷이라 과거 거래 합계와 맞지 않을 수 있습니다. 4)번은 시드의 의도된 예외 데이터가 나올 수 있으므로 결과를 보고 판단합니다.
> Supabase 환경은 `db/supabase/test-accounts.sql`(PostgreSQL 문법)을 사용합니다.

</details>

---

## 11. 서비스 계층에서 보장할 상태 규칙

| 대상 | 상태 규칙 |
| --- | --- |
| 회원 `users.status` | 관리자가 `ACTIVE ↔ SUSPENDED`만 변경. `WITHDRAWN`은 변경 불가(화면에서 만드는 기능 없음). `ACTIVE`만 로그인·신청 가능 |
| 기업 `company_tb.status` | `PENDING → APPROVED`(승인은 `PENDING`에서만), `PENDING → FEEDBACK_NEEDED`(보완 요청), `FEEDBACK_NEEDED·APPROVED → PENDING`(인증 정보·등록증 변경 시 재심사, 진위 불일치면 `FEEDBACK_NEEDED`). `REJECTED`·`SUSPENDED`로 바꾸는 코드는 없음. 심사마다 `company_review_history` 기록 |
| 행사 `events.status` | `PENDING_REVIEW → PAID_READY / FEEDBACK_REQUIRED`, `FEEDBACK_REQUIRED → PENDING_REVIEW`, `PAID_READY → PUBLISHED`(전 회차 보증금 납부), `→ COMPLETED / CANCELLED` |
| 회차 `event_sessions.status` | `SCHEDULED → IN_PROGRESS → COMPLETED`, `SCHEDULED → CANCELLED`(취소 승인·회차 삭제) |
| 신청 `registrations.status` | 신규는 `CONFIRMED` 또는 `WAITING`만 생성. `WAITING → CONFIRMED`(승격), `CONFIRMED/WAITING → CANCELLED / REJECTED`. 취소·거절 후 같은 회차 재신청은 새 행 |
| 취소·거절된 신청 | 연결된 `purchase_tb`가 `REFUNDED`이고 `refund_tb`가 1건 있어야 함 (`purchase_id`가 없는 예전 신청 제외) |
| 출석 | `CONFIRMED` 신청만, 출석 가능 시간 안에서만 1건 |
| 커뮤니티 참여 | 신청 `CONFIRMED` → 입장(`left_at` NULL), 취소·거절·회차 취소·종료 → 퇴장(`left_reason` 기록) |
| 충전 `payment_tb.status` | `READY → PAID` (또는 `CANCELED`). `PAID`가 된 건은 다시 처리하지 않음 |
| 참가비 `purchase_tb.status` | `PURCHASED → REFUNDED`만 허용 |
| 보증금 `deposit_tb.status` | `PAID → RETURN`(정상 종료) 또는 `PAID → REFUNDED`(취소 승인) |
| 환불 `refund_tb.status` | 회원: 생성 즉시 `REFUND`. 기업: `PENDING → REFUND` |
| 회차 취소 `event_cancels.status` | `PENDING → APPROVED` 또는 `PENDING → REJECTED`만 허용. 회차당 `PENDING` 1건 |

---

## 12. 설계 완료 조건

- 21개 테이블의 컬럼, 데이터 타입, NULL 허용, 제약조건이 엔티티와 일치하게 정의되어야 합니다.
- 모든 상태 컬럼은 문자열 ENUM으로 저장하고, 11장의 상태 전이만 허용해야 합니다.
- 비밀번호 저장 컬럼은 BCrypt 해시만 저장해야 합니다 (`users.password_hash`, `company_tb.password`).
- 회원·기업·행사·신청은 물리 삭제 없이 상태값으로 관리해야 합니다.
- 회원·행사·회차·신청·결제·환불의 관계가 1:1, 1:N으로 표현되어야 합니다 (N:M은 연결 테이블 사용).
- 회차당 보증금 1건, 신청당 출석 1건, 회차당 공지 1건, 외부 결제 ID 1건을 UNIQUE로 보장해야 합니다.
- 참가 신청의 잠금 대상(회차 → 회원), 처리 순서, 정원·중복 판단식이 정의되어야 합니다.
- 취소·거절과 환불·대기자 승격의 트랜잭션 범위와 롤백 조건이 정의되어야 합니다.
- 보증금 결제, 충전 완료, 출석의 잠금 대상이 정의되어야 합니다.

### 12.1 코드 확인 중 발견한 확인 필요 항목

| 번호 | 항목 | 내용 | 제안 |
| --- | --- | --- | --- |
| D-1 | 회차 취소 승인 시 보증금 환불 | `RefundService.refundCompany`는 `refund_tb`에서 해당 보증금의 `PENDING` 환불 행을 찾습니다. 그런데 기업 환불 행을 만드는 `Refund.companyBuilder()`를 호출하는 코드가 없습니다. **통합 테스트 #15에서 확인:** 보증금이 `PAID`인 회차의 취소 승인이 항상 404로 전체 롤백됩니다. | 취소 신청 저장 시 `PENDING` 환불 행을 만들거나 `refundCompany`에서 행을 새로 만들도록 담당자와 협의 |
| D-2 | 취소 승인 동시 처리 | `EventCancelService.approve`는 `event_cancels` 행을 잠그지 않습니다. | `findByIdForUpdate` 추가 검토 |
| D-3 | `events.description` 길이 | 길이 지정이 없어 MySQL에서 `VARCHAR(255)`입니다. 입력 검증에는 길이 제한이 없습니다. | `@Column(columnDefinition = "TEXT")` 또는 입력 길이 검증 추가 |
| D-4 | 미사용 컬럼 | `hold_duration_seconds`, `reservation_deposit_points`, `minimum_participants`, `minimum_check_at`은 고정값만 저장합니다. | 문서에 "현재 미사용"으로 유지하거나 정리 여부 결정 |
| D-5 | 기업 반려·정지 기능 | `CompanyStatus.REJECTED`, `SUSPENDED`는 로그인 차단 처리만 있고 상태를 바꾸는 기능이 없습니다. | 요구사항(나) 범위와 맞는지 확인 |
| D-6 | 로컬 MySQL 스키마 스크립트 | README는 로컬 MySQL 초기화 시 27개 테이블·60개 FK를 만든다고 적혀 있지만, 저장소 `src`에는 스키마 SQL이 없고 엔티티는 21개입니다. | README의 테이블 수와 스크립트 위치를 현재 기준으로 수정 |

---

[[Home]] · ← [[권한별 기능 매트릭스]] · [[사용자 시나리오 및 업무 규칙]] →
