# AGENTS.md — Codex용 안내

이 파일은 **Codex(OpenAI)**가 이 레포지토리를 열었을 때 읽는 안내입니다. 규칙의 원본은 [CLAUDE.md](./CLAUDE.md) 하나이고, 이 파일은 그 규칙을 Codex에게 그대로 알려 주는 역할만 합니다.

Codex는 작업을 시작하기 전에 **CLAUDE.md를 끝까지 읽고** 그 규칙을 따릅니다. 아래 5줄은 요약이지 대체가 아닙니다.

## 상시 규칙 5줄

1. 작업은 `docs/ROADMAP.md`의 "다음 한 수"에서만 꺼낸다.
2. 한 번에 이슈 1개·PR 1개.
3. 새로 배운 기법은 `docs/learnings/`에 3줄로 남긴다.
4. 범위 밖 아이디어는 `docs/BACKLOG.md`에만 적고 손대지 않는다.
5. 끝나면 "한 일 / 안 한 일 / 막힌 것"으로 보고한다.

## Codex가 특히 지킬 것

- **스택 고정**: React(Vite)+TypeScript, Tailwind, Hono, Cloudflare D1+Drizzle. 새 라이브러리·유료 인프라를 임의로 넣지 않습니다. 필요하면 먼저 묻습니다.
- **한국어 UI**, Pretendard, 화이트/슬레이트 + 포인트 컬러 1개. 보라색 그라데이션 금지.
- **테이블 5개·컬럼명 고정** (`users`, `brands`, `campaigns`, `channel_drafts`, `publish_targets`). 스키마는 Drizzle 마이그레이션으로만.
- **발행은 `PublisherAdapter` 인터페이스로만.** 화면에서 플랫폼 API를 직접 호출하지 않습니다.
- **비밀값은 서버에만.** `.dev.vars` 커밋 금지, 토큰을 화면·로그에 노출 금지.
- **범위 준수**: Phase 순서(1→2→3)를 지키고, AI 호출·캘린더 등 다음 Phase 기능을 미리 만들지 않습니다.

## 작업 지시서

작업을 받으면 `docs/TASK-TEMPLATE.md`의 6칸(`[목표] [배경] [할 일] [완료 기준] [제약] [보고]`)으로 정리한 뒤 시작합니다. `[완료 기준]`을 통과하지 못하면 "완료"라고 보고하지 않습니다.

## 검증 명령

```bash
npx tsc --noEmit
npm run build
npx wrangler d1 migrations apply <DB_NAME> --local
```

## 참고 문서

- [README.md](./README.md) — 개요·로컬 실행
- [DESIGN.md](./DESIGN.md) — 1단계 MVP 설계서·마스터 작업 지시서
- [docs/ROADMAP.md](./docs/ROADMAP.md) — 전체 지도(1페이지)
- [docs/BACKLOG.md](./docs/BACKLOG.md) — 지금 안 하는 것
- [docs/learnings/README.md](./docs/learnings/README.md) — 3줄 학습 노트
