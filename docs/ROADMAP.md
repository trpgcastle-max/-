# ROADMAP — 전체 지도 (1페이지 유지)

> 이 문서는 **지도**입니다. 설명서가 아닙니다. 각 항목은 `지금 단계`와 `다음 한 수`만 적습니다.
> 다음 한 수를 꺼내서 일하는 규칙은 [CLAUDE.md](../CLAUDE.md) 10절, 지금 안 할 것은 [BACKLOG.md](./BACKLOG.md)에 있습니다.
> 마지막 갱신: 2026-12-04

---

## 한 줄 목표

**친구들과 함께 쓰는 멀티채널 콘텐츠 제작·발행 웹앱.** 주제 → A/B 구성안 → 채널별 원고 → 복사/웹훅 발행 → 캘린더. 서버비 0원(Cloudflare Pages + D1).

---

## 6개 항목

| # | 항목 | 지금 단계 | 다음 한 수 |
| --- | --- | --- | --- |
| 1 | **Phase 1 · 기반** — 프로젝트 구조 · D1 스키마 5개 · 초대코드 인증 | 설계 문서 완료, 코드 미착수. 이슈 [#1](https://github.com/trpgcastle-max/-/issues/1) 열려 있음 | 이슈 #1의 1~2번(Vite+React+Tailwind+Hono+Drizzle 구조, D1 마이그레이션 5개 테이블)만 끝내고 PR 1개 올리기 |
| 2 | **Phase 2 · AI 제작 엔진** — 3단계 위저드 · 채널별 원고 생성 | Phase 1 게이트 대기 중. 설계만 있음([DESIGN.md](../DESIGN.md)) | Phase 1 통과 후, AI Provider 추상화(OpenAI/Anthropic) 한 파일과 `/create` 1단계 화면만 만들기 |
| 3 | **Phase 3 · 브랜드 · 캘린더 · 보조 발행** — `/brands` CRUD, `/calendar` 그리드, `PublisherAdapter` 4종 | 대기 중 | Phase 2 통과 후 `channel_drafts.scheduled_at`을 캘린더에 표시하는 읽기 화면부터 |
| 4 | **Phase 4 · 자동 발행 · 성과 분석** — Meta Graph API 예약 발행, 발행 결과 회수, 채널별 성과 | 아이디어만 있음. 구조는 [BACKLOG](./BACKLOG.md)의 `@aitrendmaster` 6칸 큐 참고 | Phase 3에서 복사 발행이 실제로 쓰이는지 확인한 뒤 착수 여부 결정 |
| 5 | **연계 활용** — 펜션 홍보 원고, 동네 매장 랜딩·SNS | 구상 단계. 이 앱의 첫 실제 고객은 막사발 펜션과 주변 매장 | Phase 2 완료 직후, 펜션 공지 1건을 이 앱으로 만들어 실제 발행해 보기 |
| 6 | **운영 루틴** — 주 1회(월) 30분 리뷰 · learnings 승격 | 루틴 미시작 | 매주 월요일 30분: 지난주 PR 확인 → learnings에서 1건만 골라 이슈로 승격 |

---

## 이번 주 "다음 한 수" (최대 3개)

1. 이슈 #1의 1~2번 → PR 1개 (Phase 1 구조 + D1 스키마)
2. `docs/learnings/`에 이번 주 본 것 1건 추가
3. 월요일 30분 리뷰 첫 회차 실행

> 3개를 넘기지 않습니다. 10개를 올리면 하나도 안 끝나고, 안 끝난 계획은 다음 계획을 못 믿게 만듭니다.

---

## 단계 게이트 (다음 항목으로 넘어가는 조건)

- Phase 1 → 2: `npm run dev` 로그인·이동 / `tsc --noEmit` 0개 / `npm run build` 성공 / D1 마이그레이션 처음부터 적용
- Phase 2 → 3: `/create` 3단계 완주, 채널 1개 이상 원고 저장·복사 성공
- Phase 3 → 4: 캘린더에 예약 1건이 보이고, 복사 발행 1건이 `status=published`로 기록됨

## 지금 손대지 않는 것

Meta 앱 심사, 네이버·티스토리 자동화, 이미지 생성, 팀 통계, Postiz·n8n 연동 → 전부 [BACKLOG.md](./BACKLOG.md). 여기 적힌 것은 잊힌 게 아니라 **순서를 기다리는 것**입니다.
