# CLAUDE.md

이 파일은 Claude Code(그리고 Codex)가 이 레포지토리를 열었을 때 **읽고 바로 따르는 규칙**입니다. 전체 사양은 [DESIGN.md](./DESIGN.md), 실행 방법은 [README.md](./README.md)를 따릅니다.

## 1. 프로젝트 한 줄 정의

친구들과 함께 쓰는 멀티채널 콘텐츠 제작·발행 웹앱(MVP). 주제 입력 → A/B 구성안 선택 → 채널별 원고 동시 생성 → 복사/웹훅 발행 → 캘린더 관리. **서버비 0원(Cloudflare Pages + D1)** 이 제약이자 목표입니다.

## 2. 기술 스택 — 이 조합을 벗어나지 말 것

- React (Vite) + TypeScript (strict)
- Tailwind CSS
- Hono (Cloudflare Workers / Pages Functions)
- Cloudflare D1 (SQLite) + Drizzle ORM / drizzle-kit
- 배포: Cloudflare Pages
- 인증: 초대 코드(`INVITE_CODE`) + JWT 또는 HttpOnly 쿠키
- AI: OpenAI / Anthropic — **Provider 추상화 뒤에서만** 호출

Node 전용 서버, Postgres, 별도 유료 인프라, 무거운 상태관리 라이브러리를 새로 도입하지 마세요. 필요하다고 판단되면 먼저 사용자에게 묻습니다.

## 3. UI 제약

- **한국어 UI**. 화면 문구·에러 메시지·버튼 라벨·플레이스홀더 모두 한국어. 코드 식별자만 영어.
- **Pretendard** 폰트를 CDN으로 로드하고 `font-family` 기본값으로 지정.
- **라이트 모드 SaaS 대시보드**: 화이트/슬레이트(`bg-white`, `bg-slate-50`, `text-slate-900`, `border-slate-200`) 바탕 + **포인트 컬러 1개**.
- **과도한 보라색 그라데이션 금지.** 그라데이션 배경, 보라·핑크 네온, 글래스모피즘 남용 금지.
- 모바일에서 깨지지 않아야 합니다. 각 화면은 375px 폭에서 확인.
- 입력 폼은 라벨 + 도움말 + 검증 메시지 순서를 지키고, 파괴적 동작(삭제)은 확인 단계를 둡니다.

## 4. 데이터 모델 — 테이블 5개 고정

| 테이블 | 컬럼 |
| --- | --- |
| `users` | id, email, name, password_hash, role(admin/member), created_at |
| `brands` | id, owner_id, is_shared, name, category, tone_prompt, forbidden_words, cta_link, created_at |
| `campaigns` | id, brand_id, user_id, topic, source_notes, selected_angle(A/B/custom), angle_a_json, angle_b_json, created_at |
| `channel_drafts` | id, campaign_id, platform(naver_blog\|tistory\|instagram\|threads\|x\|wordpress), title, content, hashtags, status(draft\|copied\|scheduled\|published), scheduled_at, published_url |
| `publish_targets` | id, brand_id, platform, adapter_type, config_json(암호화 또는 서버 보관) |

- 스키마 변경은 **반드시 Drizzle 마이그레이션 파일**로만 합니다. 손으로 D1을 고치지 않습니다.
- 컬럼·enum 값 이름을 위 표와 다르게 바꾸지 마세요. 바꿔야 하면 먼저 확인을 받습니다.

## 5. `PublisherAdapter` 추상화 원칙

발행 로직은 **인터페이스 하나**를 통과해야 합니다. UI·API 라우트가 특정 플랫폼 API를 직접 호출하는 코드를 쓰지 마세요.

```ts
// src/server/publishers/types.ts (개념)
export type PublishInput = {
  platform: "naver_blog" | "tistory" | "instagram" | "threads" | "x" | "wordpress";
  title: string;
  content: string;      // 마크다운/플레인 텍스트
  html?: string;        // 블로그용 HTML
  hashtags?: string[];
  config?: Record<string, unknown>;
};

export type PublishResult =
  | { ok: true; mode: "client_action" | "server_post"; publishedUrl?: string; payload?: string }
  | { ok: false; error: string };

export interface PublisherAdapter {
  type: "clipboard_copy" | "html_copy" | "webhook_post" | "wordpress_rest";
  supports(platform: PublishInput["platform"]): boolean;
  publish(input: PublishInput): Promise<PublishResult>;
}
```

1단계 구현체는 정확히 4개입니다.

| adapter_type | 하는 일 | 처리 위치 |
| --- | --- | --- |
| `clipboard_copy` | 원고 텍스트를 클립보드로 넘기고 `status=copied`로 기록 | 클라이언트 |
| `html_copy` | 블로그용 HTML(이미지 위치 가이드 포함)을 클립보드로 | 클라이언트 |
| `webhook_post` | `publish_targets.config_json`의 URL로 POST | 서버 |
| `wordpress_rest` | 워드프레스 REST API로 글 생성, `published_url` 저장 | 서버 |

- 새 발행처를 붙일 때는 **어댑터 추가 + 레지스트리 등록**만 합니다. 화면 컴포넌트는 수정하지 않습니다.
- `config_json`에는 토큰·비밀키가 들어갑니다. **클라이언트로 절대 내려보내지 말고**, 응답에서는 마스킹합니다.
- 네이버 블로그·티스토리는 공식 글쓰기 API가 없습니다(2020/2024 종료). 자동 발행 어댑터를 만들지 말고 복사 방식으로 처리합니다.

## 6. 인증·보안 규칙

- 회원가입은 **초대 코드 검증을 통과해야만** 생성. `INVITE_CODE` 미설정 시 서버는 회원가입을 거부합니다(열린 가입 금지).
- 비밀번호는 해시로만 저장(`Web Crypto`의 PBKDF2 등 Workers에서 동작하는 방식). 평문·복호화 가능한 저장 금지.
- 세션은 HttpOnly + Secure + SameSite 쿠키를 기본으로. 토큰을 `localStorage`에 넣지 않습니다.
- 모든 SQL은 Drizzle 쿼리 빌더 또는 파라미터 바인딩으로만 작성(문자열 결합 금지).
- AI API 키·웹훅 URL·발행 토큰은 서버(`.dev.vars` / D1)에만. 브라우저 번들에 포함 금지.
- `.dev.vars`는 커밋하지 않습니다. 예시는 `.dev.vars.example`에만.

## 7. 테스트 기준 — 단계별 게이트

각 Phase가 끝나면 아래를 **모두 통과**해야 다음 단계로 넘어갑니다.

1. `npm run dev` — 개발 서버가 뜨고 로그인 → `/create` → `/calendar` 이동이 된다.
2. `npx tsc --noEmit` — 타입 에러 0개.
3. `npm run build` — 프로덕션 빌드 성공.
4. `npx wrangler d1 migrations apply <DB_NAME> --local` — 마이그레이션이 처음부터 끝까지 적용된다.
5. 새 기능마다: 실패 케이스 1개(잘못된 초대 코드, 빈 주제, 미지원 플랫폼 등)를 최소 1건 수동 확인.

DB를 건드리는 변경은 **로컬 D1에서 먼저** 적용하고 확인한 뒤 커밋합니다.

## 8. 코드 구조 관례

```
src/
  client/            React (Vite) — pages/, components/, lib/
  server/            Hono 앱 — routes/, db/(schema, client), publishers/(adapters), auth/
  shared/            타입·상수(플랫폼별 글자 수 제한 등) 공유
drizzle/             마이그레이션 SQL
.github/             이슈 템플릿 등
docs/                문서(이슈 본문 등)
```

- 플랫폼 글자 수 제한(스레드 500자, X 280자, 인스타 해시태그 10~15개)과 톤 프리셋 3종은 `src/shared`에 상수로 두고 화면과 서버가 같은 값을 씁니다.
- AI 프롬프트는 `src/server/ai/prompts.ts` 한 곳에 모읍니다. 화면 컴포넌트 안에 프롬프트 문자열을 흩뿌리지 않습니다.
- 한국어 문구는 하드코딩해도 되지만, 화면별로 재사용되는 라벨은 상수화합니다.

## 9. 작업 순서

Phase 1 → 2 → 3 순서 고정. 각 Phase의 범위를 넘어서는 기능(자동 예약 발행 API 연동, Meta 심사, 이미지 생성 등)은 만들지 말고 **다음 Phase 후보로 메모**만 남깁니다. Phase 1 체크리스트는 [docs/PHASE1-ISSUE.md](./docs/PHASE1-ISSUE.md)에 있습니다.

## 10. 오케스트레이터 상시 규칙 — 매 작업 전에 이 5줄을 확인

> 기억은 머리가 아니라 레포 안 파일이 맡습니다. Codex도 같은 규칙을 따릅니다([AGENTS.md](./AGENTS.md)).
> 세부는 [ROADMAP](./docs/ROADMAP.md)(전체 지도) · [BACKLOG](./docs/BACKLOG.md)(지금 안 할 것) · [TASK-TEMPLATE](./docs/TASK-TEMPLATE.md)(지시서 6칸) · [learnings](./docs/learnings/README.md)(3줄 학습 노트).

1. 작업은 `docs/ROADMAP.md`의 "다음 한 수"에서만 꺼낸다.
2. 한 번에 이슈 1개·PR 1개.
3. 새로 배운 기법은 `docs/learnings/`에 3줄로 남긴다.
4. 범위 밖 아이디어는 `docs/BACKLOG.md`에만 적고 손대지 않는다.
5. 끝나면 "한 일 / 안 한 일 / 막힌 것"으로 보고한다.

### 작업 시작 30초 체크

- [ ] `docs/ROADMAP.md`에서 이번 "다음 한 수" 한 줄을 확인했다.
- [ ] `docs/TASK-TEMPLATE.md` 6칸으로 지시서를 채웠다. (특히 `[완료 기준]`)
- [ ] `docs/BACKLOG.md`는 읽기만 했다. 거기 있는 기능은 만들지 않는다.
- [ ] 끝난 뒤 `ROADMAP.md`의 `지금 단계`를 갱신했다.

### 보고 형식 (고정)

```
한 일: (PR 링크 + 실제로 바뀐 것)
안 한 일: (의도적으로 안 한 것, 다음 Phase로 넘긴 것)
막힌 것: (에러·권한·결정이 필요한 것. 없으면 "없음")
```

"완료"는 `[완료 기준]`을 실제로 통과했을 때만 씁니다. 확인하지 못했으면 "확인 못 함"이라고 씁니다.
