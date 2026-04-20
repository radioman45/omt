# 학습 여정 로그 (Journey Log)

> 2개월간 1on1 AI 튜터·멘토 학습의 "기억·동반자" 역할을 하는 로그.
> 매일 학습 종료 시 Claude Code(daily-companion)가 1개 엔트리를 추가한다.
> Day 7·Day 14 등 주기 점검은 retrospector가 이 로그 전체를 읽고 회고를 수행한다.

---

## 사용법

- **기록 주체**: Claude Code 하네스의 daily-companion 에이전트. 사용자가 직접 쓰는 것도 환영.
- **기록 시점**: 매일 학습 종료 루틴(오늘 한 일 3문장 + 내일 이어갈 지점) 때.
- **민감정보**: [`sensitive-data-rules.md`](./sensitive-data-rules.md) 치환 규칙을 반드시 적용한 뒤 인용. 실명·실 급여·실 평가 등급 금지.
- **참조 경로 규칙**: 파일 링크는 `_workspace/` 기준 상대경로 또는 같은 폴더 내 파일명.

## 엔트리 포맷

```
### Day N — YYYY-MM-DD

- **학습 내용**: (Phase/챕터/핵심 개념 1~3줄)
- **사용 도구**: (Claude Code / DeepTutor / Codex 중 해당)
- **결과물**: (artifacts-index.md의 행과 연결. 파일 경로 또는 "예정")
- **막힌 점**: (구체적 증상. 없으면 "없음")
- **내일 이어갈 지점**: (다음 세션 첫 3분에 무엇부터?)
```

---

## 엔트리

### Day 1 — 2026-04-20

- **학습 내용**: 하네스 세팅 완료. 도구 역할 분리(Claude Code=지휘탑+실습 / DeepTutor=교재 / Codex=선택 보조) 확정. 커리큘럼 역순 Phase 맵(10→11→14→15) 합의.
- **사용 도구**: Claude Code (setup-guide 에이전트)
- **결과물**: `_workspace/` 초기 파일 5종 (journey-log.md / artifacts-index.md / mentor-principles.md / setup-checklist.md / sensitive-data-rules.md)
- **막힌 점**: 없음
- **내일 이어갈 지점**: DeepTutor 설치 완료 후 Phase 10 프롬프트 챕터 시작. HR_AX.md 기반 첫주 HR 적용 과제를 Claude Code 세션에서 티키타카로 결정.

### Day 1 (연장) — 2026-04-20 저녁 중단

- **진행 내용 (외부 세팅 1/3)**:
  - DeepTutor clone 완료 → `C:\Users\yhlee\Desktop\myprojects\DeepTutor`
  - Python 3.13 → 3.12.8 재설치 (병행), venv 재생성
  - `PYTHONUTF8=1` 환경변수로 CP949 인코딩 문제 해결, pip 서버 의존성 설치 완료
  - Windows 예약 포트 충돌로 백엔드 포트 `8001 → 9001` 변경 (프론트 3782 유지)
  - Setup Tour 진입 → 브라우저 Settings에서 OpenAI API 키 입력, LLM(gpt-4o-mini) / Embedding(text-embedding-3-large, dim 3072) 프로필 구성
- **현재 막힌 점 (재개 시 1순위)**: Diagnostics `Run test` 실행 시 `[info] Token options: {"max_completion_tokens": 4096}` 라인에서 응답이 멈춤. 백엔드가 api.openai.com으로 HTTPS 요청을 보낸 뒤 응답 미수신 상태로 추정. 네트워크/방화벽/프록시/보안 프로그램 차단 가능성.
- **보안 이슈**: 대화 중 실수로 구 OpenAI 키 `sk-proj-J2JY4V...`를 채팅에 노출 → 반드시 platform.openai.com에서 **Revoke** 했는지 재확인 필요. 현재 Settings에 입력된 키가 폐기된 구키인지 신규 키인지 확실치 않음 → 재개 시 신규 키인지 검증.
- **내일 이어갈 지점**:
  1. 구 API 키 폐기 여부 재확인, 필요 시 신규 키 발급 후 Settings 재입력
  2. 새 PowerShell에서 `curl.exe -i https://api.openai.com/v1/models -H "Authorization: Bearer <키>"` 로 네트워크 직접 진단 (A/B/C/D 분기)
  3. 진단 결과에 따라 방화벽·프록시 해제 또는 DeepTutor 재설정
  4. Apply 클릭 → 새로고침 → Diagnostics 재시도 → 성공 시 Phase 10 학습 시작

---

<!-- Day 2부터 위 포맷으로 추가 -->
