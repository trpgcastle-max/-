# [Phase 1] 프로젝트 초기화 · Cloudflare D1 스키마 · 초대코드 인증 구현

> 이 문서는 GitHub 이슈 본문으로 그대로 등록하는 초안입니다. 완료 기준을 모두 통과해야 Phase 2로 넘어갑니다.

## 배경

친구들과 함께 쓰는 멀티채널 콘텐츠 제작·발행 웹앱의 **1단계 MVP**를 시작합니다. 서버비 0원을 위해 Cloudflare Pages + D1 조합을 쓰고, Phase 1은 이후 모든 기능이 올라갈 토대(프로젝트 구조 · DB 스키마 · 인증)를 만듭니다.

전체 사양: [DESIGN.md](../DESIGN.md) · 작업 규칙: [CLAUDE.md](../CLAUDE.md)

## 범위

### 1. 프로젝트 기본 구조
- [ ] Vite + React + TypeScript(strict) + Tailwind CSS 세팅
- [ ] Hono 앱을 Pages Functions(`functions/api/[[route]].ts`)로 연결
- [ ] Drizzle ORM + drizzle-kit 세팅, `wrangler.toml`에 D1 바인딩 정의
- [ ] Pretendard 로드, 라이트 모드 SaaS 기본 레이아웃(사이드바 + 상단바) 구성
- [ ] 라우팅: `/login`, `/brands`, `/create`, `/calendar`, `/settings` 자리 만들기
- [ ] 스크립트: `dev`, `build`, `typecheck`, `db:generate`, `db:migrate:local`

### 2. D1 스키마 · 마이그레이션
- [ ] `users` — id, email, name, password_hash, role(admin/member), created_at
- [ ] `brands` — id, owner_id, is_shared, name, category, tone_prompt, forbidden_words, cta_link, created_at
- [ ] `campaigns` — id, brand_id, user_id, topic, source_notes, selected_angle(A/B/custom), angle_a_json, angle_b_json, created_at
- [ ] `channel_drafts` — id, campaign_id, platform, title, content, hashtags, status(draft/copied/scheduled/published), scheduled_at, published_url
- [ ] `publish_targets` — id, brand_id, platform, adapter_type, config_json
- [ ] 외래키·인덱스(`campaigns.brand_id`, `channel_drafts.campaign_id`, `channel_drafts.scheduled_at`) 정의
- [ ] `channel_drafts.platform`·`status`, `users.role`, `campaigns.selected_angle` 값 제약(check) 적용
- [ ] `drizzle/` 마이그레이션 SQL 생성 및 로컬 적용 확인
- [ ] `email` 유니크 제약

### 3. 초대 코드 기반 인증
- [ ] `INVITE_CODE` 환경변수 검증 로직 (`.dev.vars` / `.dev.vars.example` 정리)
- [ ] `POST /api/auth/signup` — 이메일·이름·비밀번호·초대코드, 초대코드 불일치 시 403
- [ ] 비밀번호 해시 저장(Web Crypto PBKDF2, Workers 동작)
- [ ] `POST /api/auth/login` / `POST /api/auth/logout`
- [ ] HttpOnly + Secure + SameSite 쿠키 세션, 만료 처리
- [ ] 보호 라우트 미들웨어 — 미로그인 시 `/login`으로 리다이렉트, API는 401
- [ ] `/login` 화면 (로그인 / 초대코드 가입 탭), 한국어 문구·검증 메시지
- [ ] 최초 가입자는 `admin`, 이후 가입자는 `member`로 저장

## 완료 기준 (Definition of Done)

1. `npm run dev` — 로그인 화면이 뜨고, 초대코드로 가입 → 로그인 → `/create` 이동 → 로그아웃까지 동작한다.
2. 잘못된 초대코드로 가입 시 403과 한국어 안내가 표시된다.
3. `npx tsc --noEmit` 타입 에러 0개.
4. `npm run build` 성공.
5. `npx wrangler d1 migrations apply <DB_NAME> --local` 이 빈 DB에서 처음부터 끝까지 적용된다.
6. `users` / `brands` / `campaigns` / `channel_drafts` / `publish_targets` 5개 테이블이 스키마·컬럼명 그대로 생성된다.
7. 로그인 세션 쿠키가 `HttpOnly`로 설정되고, 토큰이 `localStorage`에 저장되지 않는다.
8. `.dev.vars`가 `.gitignore`에 포함되어 커밋되지 않는다.
9. 화면이 375px 폭에서 가로 스크롤 없이 표시된다.

## 이번 Phase에서 하지 않는 것

- AI 호출·원고 생성(Phase 2)
- 캘린더 그리드·브랜드 CRUD 화면(Phase 3)
- 네이버·티스토리 자동 발행, Meta/유튜브 OAuth(범위 외)
- `PublisherAdapter` 구현체 — Phase 1에서는 인터페이스 파일과 레지스트리 골격만 둡니다.
