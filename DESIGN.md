# 1단계 MVP 설계서 · 우리만의 멀티채널 스튜디오

> 서버비 0원 · Cloudflare Pages + Hono + D1 기반
> 이 문서는 Claude Code / Codex에 그대로 전달하는 **마스터 작업 지시서**를 포함합니다. 아래 `[마스터 작업 지시서]` 절부터 끝까지가 실제 프롬프트 본문입니다.

---

## 0. 목표

- **친구들과 함께 쓰는** 멀티채널 콘텐츠 제작·발행 웹앱(MVP)을 만든다.
- 주제 하나 → A/B 구성안 비교 → 5~6개 채널 맞춤 원고 동시 생성 → 복사/웹훅 발행 → 캘린더 관리.
- **서버비 0원** 기준: Cloudflare Pages(정적·Functions) + Cloudflare D1(SQLite). 유료 VPS 없이 운영한다.
- 사용자는 한국어 사용자(사장님·1인 사업자·부업 운영자). 개발 지식은 얕고, 결과물의 문장 품질과 "바로 복사해서 붙여넣기"를 중시한다.

## 1. 추천 기술 스택

| 영역 | 선택 |
| --- | --- |
| 프론트엔드 | **React (Vite) + TypeScript** |
| 스타일 | **Tailwind CSS** |
| 백엔드 | **Hono (Cloudflare Workers / Pages Functions)** |
| DB | **Cloudflare D1 (SQLite)** |
| ORM / 마이그레이션 | **Drizzle ORM** (+ drizzle-kit) |
| 배포 | **Cloudflare Pages** (GitHub 푸시 시 자동 배포) |
| 인증 | 초대 코드(`INVITE_CODE`) 가입 + JWT 또는 HttpOnly 쿠키 |
| AI | OpenAI / Anthropic API (Provider 추상화) |

## 2. 핵심 DB 테이블 5개

1. **`users`** — `id`, `email`, `name`, `password_hash`, `role`(admin/member), `created_at`
2. **`brands`** — `id`, `owner_id`, `is_shared`, `name`, `category`, `tone_prompt`, `forbidden_words`, `cta_link`, `created_at`
3. **`campaigns`** — `id`, `brand_id`, `user_id`, `topic`, `source_notes`, `selected_angle`(A/B/custom), `angle_a_json`, `angle_b_json`, `created_at`
4. **`channel_drafts`** — `id`, `campaign_id`, `platform`(naver_blog|tistory|instagram|threads|x|wordpress), `title`, `content`, `hashtags`, `status`(draft|copied|scheduled|published), `scheduled_at`, `published_url`
5. **`publish_targets`** — `id`, `brand_id`, `platform`, `adapter_type`, `config_json`(암호화 또는 서버 보관)

## 3. 핵심 화면 4개

1. **`/brands`** — 브랜드·톤앤매너 설정
2. **`/create`** — 3단계 제작실(주제 입력 → A/B 방향 선택 → 멀티채널 캔버스)
3. **`/calendar`** — 주간·월간 발행 캘린더
4. **`/settings`** — AI API 키·발행 웹훅 설정

## 4. 확장성 설계

발행 기능을 **`PublisherAdapter` 인터페이스**로 분리한다. 1단계에서는 아래 4개 구현체로 바로 쓸 수 있게 하고, 나중에 Meta API나 Postiz를 붙일 때 UI를 뜯어고치지 않는다.

- `clipboard_copy` — 네이버 블로그·티스토리·인스타·스레드 등 공식 API가 없는 채널의 원고 복사
- `html_copy` — 블로그용 HTML 복사(서식·이미지 위치 가이드 포함)
- `webhook_post` — n8n·Make 등 사용자 웹훅으로 발행 위임
- `wordpress_rest` — 워드프레스 REST API 직접 발행

## 5. 참고 오픈소스

- **Postiz** (`gitroomhq/postiz-app`) — Next.js + NestJS + Postgres 구조, 30여 개 채널 연동, MCP 서버·CLI 내장. AGPL-3.0(내부용이면 소스 공개 의무 없음). 2단계 자동 발행 엔진 후보.
- **OpenPost** (`clawnify/OpenPost`) — Preact + Tailwind + Hono + Cloudflare D1, MIT. 채널별 글자 수 제한·미리보기·캘린더·큐 구조를 참고.

## 6. 시작 전 알아야 할 현실 제약

- **제약 1 · 네이버 블로그 & 티스토리 API 종료** — 네이버 블로그(2020년)와 티스토리(2024년)는 공식 글쓰기 API가 닫혔다. 인스타·스레드·X·워드프레스는 API로 자동 발행할 수 있지만, 네이버·티스토리는 **원고 + HTML '원클릭 복사'** 로 처리한다. (Playwright 임시저장 자동화는 저품질 위험이 있어 1단계 범위에서 제외)
- **제약 2 · 메타·유튜브 OAuth 심사** — 여러 친구 계정에 대신 글을 쓰려면 각 플랫폼 개발자 앱 심사가 필요하고 몇 주가 걸린다. 1단계에서는 복사·웹훅 중심으로 가고 API 자동화는 심사 이후로 미룬다.

---

# 마스터 작업 지시서 (Claude Code · Codex)

> 아래 블록 전체가 프롬프트 본문입니다. 새 폴더에서 Claude Code를 열고 그대로 붙여넣으면 됩니다.

```text
당신은 풀스택 TypeScript 아키텍트다. 아래 사양에 맞춰 친구들과 함께 쓰는 멀티채널 콘텐츠 제작·발행 웹앱(MVP)을 구축하라.
모든 작업은 아래 Phase 1 → 2 → 3 순서로 진행하며, 각 단계가 끝날 때마다 로컬 테스트(`npm run dev` / 타입체크)를 통과한 뒤 다음 단계로 넘어간다.

[기술 스택 및 제약]
- Monorepo 또는 단일 풀스택 구조: React(Vite) + TypeScript + Tailwind CSS + Hono + Cloudflare D1(Drizzle ORM) + Cloudflare Pages Functions
- UI 언어: 한국어, 폰트: Pretendard, 깔끔한 라이트 모드 SaaS 대시보드 (과도한 보라색 그라데이션 금지, 화이트/슬레이트 + 포인트 컬러 1개)
- 발행 구조는 반드시 확장 가능한 `PublisherAdapter` 패턴으로 추상화한다. (1단계 구현체: `clipboard_copy`, `html_copy`, `webhook_post`, `wordpress_rest`)

[Phase 1. 프로젝트 초기화 · DB 스키마 · 인증]
1. Vite + React + Tailwind + Hono + Drizzle ORM(Cloudflare D1) 기본 구조를 세팅하라.
2. D1 스키마를 작성하라:
   - `users`: id, email, name, password_hash, role(admin/member), created_at
   - `brands`: id, owner_id, is_shared, name, category, tone_prompt, forbidden_words, cta_link, created_at
   - `campaigns`: id, brand_id, user_id, topic, source_notes, selected_angle(A/B/custom), angle_a_json, angle_b_json, created_at
   - `channel_drafts`: id, campaign_id, platform(naver_blog|tistory|instagram|threads|x|wordpress), title, content, hashtags, status(draft|copied|scheduled|published), scheduled_at, published_url
   - `publish_targets`: id, brand_id, platform, adapter_type, config_json(암호화 또는 서버 보관)
3. 초대 코드(`INVITE_CODE` 환경변수) 기반 회원가입 + JWT(또는 HttpOnly 쿠키) 로그인/로그아웃을 구현하라.

[Phase 2. 핵심 AI 제작 엔진 (3단계 위저드)]
1. AI Provider 추상화(`OpenAI` 또는 `Anthropic` API 키 지원, `.dev.vars` 및 설정 화면에서 키 관리 가능).
2. `/create` 3단계 제작 화면 구현:
   - Step 1: 브랜드 선택 + 주제/핵심 메모 입력 + 생성할 플랫폼 다중 체크
   - Step 2: AI가 서로 다른 관점의 A/B 구성안(제목 훅, 핵심 메시지 3줄, 타겟 감정)을 JSON으로 생성해 나란히 비교 → 사용자가 A/B 선택(또는 수정 요청)
   - Step 3 (멀티채널 캔버스): 선택한 플랫폼별 규칙에 맞춰 원고 동시 생성
     * 네이버 블로그: 서론-본론-소제목-마무리(이미지 삽입 위치 가이드 `[사진: ...]` 포함, SEO 키워드 자연 배치)
     * 티스토리: 마크다운 및 HTML 복사 지원
     * 인스타그램: 훅 첫 줄 + 본문 + 해시태그(10~15개) + 모바일 피드 미리보기
     * 스레드 / X: 500자·280자 제한 실시간 카운터 + 타래(스레드) 자동 분할 지원
3. 각 채널 카드마다 [원고 수정 요청(재생성)], [텍스트 복사], [HTML 복사(블로그용)], [웹훅/워드프레스 발행] 버튼을 제공하라.

[Phase 3. 캘린더 · 브랜드 관리 · 배포 준비]
1. `/brands`: 내 브랜드 및 친구들과 공유하는 브랜드 CRUD + 말투 프리셋 3종(친근한 사장님, 정보성 전문가, 담백한 후기형).
2. `/calendar`: `channel_drafts`의 `scheduled_at`과 `status`를 월간/주간 그리드로 보여주고, 클릭 시 원고 모달 오픈.
3. 로컬 D1 마이그레이션 스크립트, `.dev.vars.example`, Cloudflare Pages 배포용 `wrangler.toml` 및 `README.md`(초기 설정 5단계)를 작성하고 전체 빌드(`npm run build`)를 검증하라.
```

**Codex 활용 팁** — Claude Code로 Phase 1~3을 다 만든 뒤, Codex에게 `"전체 보안(초대코드·JWT·SQL인젝션)·모바일 반응형 깨짐·D1 마이그레이션 누락 점검해 줘"`를 돌리면 완성도가 훨씬 탄탄해진다.

---

## 부록 · Phase 4 이후 후보 (범위 외)

- Postiz를 저가 VPS 또는 켜두는 PC의 Docker에 올려 API로 연결 → 실제 자동 예약 발행
- n8n으로 예약 발행·발행 결과 회수 자동화
- 팀 사용량 통계, 원고 버전 히스토리, 이미지 생성 연동
