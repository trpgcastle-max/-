# 멀티채널 콘텐츠 제작·발행 스튜디오

친구들과 함께 쓰는 **멀티채널 콘텐츠 제작·발행 웹앱(MVP)**입니다.
주제를 하나 넣으면 AI가 서로 다른 관점의 **A/B 구성안**을 만들어 나란히 보여주고, 고른 방향으로 **네이버 블로그 · 티스토리 · 인스타그램 · 스레드 · X · 워드프레스**에 맞춘 원고를 한 번에 생성합니다. 브랜드별 말투·금지어·고정 CTA를 기억하고, 발행은 복사 / HTML 복사 / 웹훅 / 워드프레스 REST로 처리합니다.

**서버비 0원**을 기준으로 설계했습니다 — Cloudflare Pages + Cloudflare D1.

---

## 현재 상태

이 레포지토리는 **설계 문서 단계**입니다. 코드는 Phase 1부터 이 문서들을 기준으로 작성합니다.

| 파일 | 내용 |
| --- | --- |
| `README.md` | 프로젝트 개요·기술 스택·로컬 실행·로드맵 (이 문서) |
| `DESIGN.md` | 1단계 MVP 설계서 + Claude Code · Codex 마스터 작업 지시서 전문 |
| `CLAUDE.md` | Claude Code / Codex가 이 레포를 열었을 때 바로 따를 규칙 요약 |
| `docs/PHASE1-ISSUE.md` | Phase 1 이슈 본문(체크리스트·완료 기준) |
| `AGENTS.md` | Codex용 안내 (규칙 원본은 `CLAUDE.md`) |
| `docs/ROADMAP.md` | 전체 지도 1페이지 — 6개 항목의 `지금 단계 / 다음 한 수` |
| `docs/BACKLOG.md` | 지금 당장 하지 않을 아이디어 보관함 |
| `docs/TASK-TEMPLATE.md` | 에이전트에게 주는 작업 지시서 6칸 템플릿 |
| `docs/learnings/` | 유튜브·SNS에서 배운 기법 3줄 노트 (주 1회 월요일 30분 리뷰) |

---

## 기술 스택

| 영역 | 선택 |
| --- | --- |
| 프론트엔드 | React (Vite) + TypeScript |
| 스타일 | Tailwind CSS |
| 백엔드 | Hono (Cloudflare Workers / Pages Functions) |
| DB | Cloudflare D1 (SQLite) |
| ORM / 마이그레이션 | Drizzle ORM + drizzle-kit |
| 인증 | 초대 코드(`INVITE_CODE`) 가입 + JWT 또는 HttpOnly 쿠키 세션 |
| AI | OpenAI / Anthropic API (Provider 추상화) |
| 배포 | Cloudflare Pages (GitHub 푸시 시 자동 배포) |

**UI 원칙**: 한국어 UI, Pretendard 폰트, 깔끔한 라이트 모드 SaaS 대시보드. 과도한 보라색 그라데이션 금지, 화이트/슬레이트 바탕 + 포인트 컬러 1개.

---

## 로컬 실행

> Phase 1 구현이 끝나면 아래 순서로 동작합니다. 지금은 문서만 있는 상태라 명령이 아직 실행되지 않습니다.

```bash
# 1) 의존성 설치
npm install

# 2) 환경 변수 준비
cp .dev.vars.example .dev.vars
#   INVITE_CODE=원하는초대코드
#   JWT_SECRET=아무_긴_문자열
#   OPENAI_API_KEY=... (또는 ANTHROPIC_API_KEY=...)

# 3) 로컬 D1 생성 및 마이그레이션
npx wrangler d1 create multichannel-content-studio
npx wrangler d1 migrations apply multichannel-content-studio --local

# 4) 개발 서버 + 프론트엔드
npm run dev

# 5) 배포 전 검증
npm run build
```

---

## 로드맵

### Phase 1 — 프로젝트 초기화 · DB 스키마 · 인증
- Vite + React + Tailwind + Hono + Drizzle ORM(Cloudflare D1) 기본 구조 세팅
- 핵심 테이블 5개(`users`, `brands`, `campaigns`, `channel_drafts`, `publish_targets`) 스키마 및 마이그레이션
- 초대 코드(`INVITE_CODE`) 기반 회원가입 + JWT(또는 HttpOnly 쿠키) 로그인/로그아웃
- 로컬 테스트(`npm run dev` / 타입체크) 통과

### Phase 2 — 핵심 AI 제작 엔진 (3단계 위저드)
- AI Provider 추상화(OpenAI / Anthropic, `.dev.vars` 및 설정 화면에서 키 관리)
- `/create` 3단계: ① 브랜드 선택 + 주제·메모 입력 + 플랫폼 다중 선택 → ② A/B 구성안 JSON 비교·선택(수정 요청) → ③ 플랫폼별 규칙에 맞춘 원고 동시 생성
- 채널 카드별 [`원고 수정 요청(재생성)`] [`텍스트 복사`] [`HTML 복사`] [`웹훅/워드프레스 발행`] 버튼
- 공식 글쓰기 API가 닫힌 네이버 블로그·티스토리는 **원고 + 원클릭 복사**로 처리

### Phase 3 — 캘린더 · 브랜드 관리 · 배포 준비
- `/brands`: 내 브랜드 + 친구들과 공유하는 브랜드 CRUD, 말투 프리셋 3종(친근한 사장님 / 정보성 전문가 / 담백한 후기형)
- `/calendar`: `channel_drafts.scheduled_at`·`status`를 월간/주간 그리드로 표시, 클릭 시 원고 모달
- D1 마이그레이션 스크립트, `.dev.vars.example`, `wrangler.toml`, `README.md`(초기 설정 5단계) 정리 및 `npm run build` 검증

---

## 설계 핵심

### DB 테이블 5개

| 테이블 | 역할 | 주요 컬럼 |
| --- | --- | --- |
| `users` | 친구 계정 | id, email, name, password_hash, role(admin/member), created_at |
| `brands` | 브랜드·톤앤매너 | id, owner_id, is_shared, name, category, tone_prompt, forbidden_words, cta_link, created_at |
| `campaigns` | 제작 단위(주제·선택 방향) | id, brand_id, user_id, topic, source_notes, selected_angle(A/B/custom), angle_a_json, angle_b_json, created_at |
| `channel_drafts` | 채널별 원고 | id, campaign_id, platform, title, content, hashtags, status(draft/copied/scheduled/published), scheduled_at, published_url |
| `publish_targets` | 자동 발행 연결 설정 | id, brand_id, platform, adapter_type, config_json(암호화 또는 서버 보관) |

### 화면 4개
- `/brands` — 브랜드·톤앤매너 설정
- `/create` — 3단계 제작실(주제 입력 → A/B 방향 선택 → 멀티채널 캔버스)
- `/calendar` — 주간·월간 발행 캘린더
- `/settings` — AI API 키·발행 웹훅 설정

### 발행 구조는 `PublisherAdapter`로 추상화
1단계 구현체는 `clipboard_copy`, `html_copy`, `webhook_post`, `wordpress_rest` 4개입니다. 나중에 Meta API나 Postiz를 붙여도 UI를 뜯어고치지 않습니다. 자세한 인터페이스 규칙은 [CLAUDE.md](./CLAUDE.md), 전체 사양은 [DESIGN.md](./DESIGN.md)를 참고하세요.

---

## 참고한 오픈소스 · 현실 제약

- **Postiz** (`gitroomhq/postiz-app`) — 30여 개 채널 자동 발행, MCP 서버·CLI 내장. AGPL-3.0, 내부용이면 소스 공개 의무 없음. 2단계 자동 발행 엔진 후보.
- **OpenPost** (`clawnify/OpenPost`) — Preact + Tailwind + Hono + Cloudflare D1, MIT. 글자 수 제한·미리보기·캘린더·큐 구조 참고용.
- **제약 1** 네이버 블로그(2020년)·티스토리(2024년) 공식 글쓰기 API 종료 → 원고 + HTML 원클릭 복사로 처리.
- **제약 2** 메타(인스타·스레드)·유튜브는 다계정 대행 발행 시 앱 심사 필요 → 1단계에서는 복사·웹훅 중심, API 자동화는 심사 후.
