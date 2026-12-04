# 작업 지시서 템플릿 — 6칸

> 에이전트(클로드 코드·코덱스)에게 일을 던질 때는 **이 6칸만** 채웁니다.
> 6칸이 다 차 있으면 "했다고 하는데 안 된" 결과가 거의 사라집니다. 특히 `[완료 기준]`이 제일 중요합니다.

```text
[목표] 한 문장. 끝났을 때 무엇이 보이면 성공인지.

[배경] 왜 하는지 + 읽을 파일 경로 (DESIGN.md, CLAUDE.md, docs/ROADMAP.md, docs/learnings/...)

[할 일] 3개 이하. 한 번에 한 덩어리. 넘버링해서 적기.

[완료 기준] 눈으로 확인 가능한 것. 예: npm run dev 로 /create 화면이 뜨고, 초안 1건이 D1에 저장된다.

[제약] 스택 유지, 유료 API 새로 쓰지 않기, 원본 사이트 복사 금지, 범위 밖 기능 만들지 않기.

[보고] PR 링크 + 한 일 / 안 한 일 / 막힌 것.
```

---

## 채우는 요령

| 칸 | 이렇게 | 피해야 할 것 |
| --- | --- | --- |
| `[목표]` | "친구가 초대 코드로 가입해서 로그인할 수 있다" | "인증 개선" |
| `[배경]` | "Phase 1 첫 이슈라서. DESIGN.md 2절 테이블이 기준" | "알아서 잘" |
| `[할 일]` | 3개 이하, 동사로 시작 | 10개 나열 |
| `[완료 기준]` | 명령·화면·레코드로 확인 | "잘 동작함" |
| `[제약]` | 지키지 않으면 되돌려야 하는 것 | (비워 두기) |
| `[보고]` | 정해진 3줄 형식 | "요약해 줘" |

---

## 작성 예시 (Phase 1 첫 이슈)

```text
[목표] 친구가 초대 코드로 가입하고 로그인해서 /create 화면까지 들어갈 수 있다.

[배경] Phase 1의 첫 이슈. 기준 문서는 DESIGN.md 2절(테이블 5개)와 docs/PHASE1-ISSUE.md 3절(인증).

[할 일]
1. Vite+React+TS+Tailwind, Hono(Pages Functions), Drizzle 설정과 스크립트(dev/build/typecheck) 만들기
2. D1 마이그레이션으로 users/brands/campaigns/channel_drafts/publish_targets 5개 테이블 생성
3. INVITE_CODE 검증 + PBKDF2 해시 + HttpOnly 쿠키 로그인/로그아웃 API

[완료 기준]
- npm run dev 로 /login이 뜨고, 틀린 초대 코드는 403 + 한국어 안내
- 맞는 코드로 가입 → 로그인 → /create 이동
- npx tsc --noEmit 에러 0개, npm run build 성공
- npx wrangler d1 migrations apply ... --local 이 빈 DB에서 통과

[제약] 스택 변경 금지. D1을 손으로 고치지 말고 마이그레이션 파일로만. AI 호출·캘린더는 만들지 않기(Phase 2·3).

[보고] PR 링크 + 한 일 / 안 한 일 / 막힌 것.
```

---

## 에이전트에게 함께 붙일 것

- 항상 `CLAUDE.md`(코덱스는 `AGENTS.md`)를 먼저 읽게 합니다.
- 작업이 끝나면 `docs/ROADMAP.md`의 해당 항목 `지금 단계`를 갱신하고, 새로 배운 기법은 `docs/learnings/` 3줄로 남깁니다.
- 범위 밖 아이디어가 나오면 코드에 넣지 말고 `docs/BACKLOG.md`에만 적게 합니다.
