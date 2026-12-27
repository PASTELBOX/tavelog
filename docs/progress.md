# 진행 상황

새 세션은 이 파일부터 읽는다. 끝난 일은 짧게 줄이고 지금 상태만 남긴다.

## 지금 단계

개발 준비 (2026-12-23). 코드는 아직 없다.

## 끝난 일

- 범위, 정책, 기술 확정 (`CLAUDE.md`)
- API 명세 17개 (`docs/openapi.yaml`)
- 테이블 설계 초안 (`docs/erd.md`)

## 다음 할 일

- [x] ERD "내가 정할 것" 1: ID 형식 → UUID v7 + BINARY(16) (`docs/decisions/0001-id-format.md`, "선택과 이유"는 직접 채우기)
- [x] ERD "내가 정할 것" 2: 중복 예약 방지 → 생성 컬럼 + UNIQUE (`docs/decisions/0002-duplicate-reservation.md`)
- [x] openapi.yaml과 erd.md의 남은 어긋남 정리 (이메일 길이, region 타입, capacity CHECK)
- [ ] `api/`에 NestJS, `web/`에 Next.js 기본 구조 만들기
- [ ] 빈 화면을 AWS에 배포하기

## 막힌 점

- 없음
