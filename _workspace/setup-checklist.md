# 세팅 체크리스트 (사용자 직접 수행)

> Day 1에 사용자가 하네스 **바깥**에서 수행해야 하는 외부 작업.
> 모두 끝나면 Day 2부터 일일 루틴(daily-companion) 진입 가능.
>
> 도구 구성 (2026-04-20 수정): **Claude Code** = 지휘탑·멘토 + 실습, **DeepTutor** = 교재, **Codex** = 선택 보조.

---

## A. DeepTutor 설치 (필수)

교재 학습 전담 도구. Phase 10 프롬프트 챕터 학습에 첫 투입된다.

- [ ] **A-1. 레포 clone**
  ```powershell
  git clone https://github.com/HKUDS/DeepTutor.git
  ```
  설치 위치는 `C:\Users\yhlee\Desktop\myprojects\` 아래를 권장 (OMT와 형제 폴더).

- [ ] **A-2. OpenAI API 키 준비 및 환경변수 설정**
  - platform.openai.com 에서 API 키 발급 (결제수단 등록 필요, 소액부터).
  - PowerShell 영구 설정:
    ```powershell
    [System.Environment]::SetEnvironmentVariable('OPENAI_API_KEY','sk-...','User')
    ```
  - 새 터미널 열어 `echo $env:OPENAI_API_KEY`로 값이 찍히는지 확인.

- [ ] **A-3. DeepTutor 실행 환경 구성**
  - 레포 README의 설치 절차(Python 의존성 설치 등)를 그대로 따른다.
  - 최초 실행이 1회 성공하면 검증 충분.

- [ ] **A-4. 첫 교재 PDF 준비 (Phase 10 관련)**
  - 프롬프트 엔지니어링 관련 챕터/논문/가이드 1개.
  - 후보는 Day 2 세션 시작 때 Claude Code와 함께 고른다 (지금 확정 불필요).

- [ ] **A-5. (선택) Claude 스킬판 검토**
  - [`github.com/ndpvt-web/deeptutor-claude-skill`](https://github.com/ndpvt-web/deeptutor-claude-skill) — Claude 환경 통합 버전. 취향껏 병행 가능. 필수 아님. **Day 1 안에 본판/스킬판 중 하나로 확정** (Day 1 이후 변경 금지).

## B. Codex 설치 (선택)

Claude Code와 **병행** 실습을 원할 때만.

- [ ] **B-1. 설치 필요성 판단**: "같은 문제에 다른 모델 시각이 필요하다" 싶을 때만 설치. 초반엔 건너뛰어도 무방.
- [ ] **B-2. 설치 시 `/codex:setup` 스킬로 상태 점검**: Claude Code 내부에서 `/codex:setup` 실행하면 로컬 Codex CLI 준비 상태를 확인해준다.

## C. OMT 폴더 확인 (이미 완료)

- [x] **C-1. Claude Code 실습 폴더로 OMT 사용 중** (`c:\Users\yhlee\Desktop\myprojects\OMT`)
- [x] **C-2. HR_AX.md 배치 완료** (`OMT\HR AX.md`)
- [x] **C-3. `_workspace/` 자동 생성됨** — Day 1 산출물 5종 여기에 있음.

## D. HR_AX.md 치환 규칙 숙지 (필수)

- [ ] **D-1. [`sensitive-data-rules.md`](./sensitive-data-rules.md) 정독** — 치환 대상·예시·적용 범위를 머리에 넣는다.
- [ ] **D-2. 실습 첫 사용 전**: HR_AX.md를 Claude Code 세션에서 인용할 때 "치환 버전으로" 라고 명시하는 습관 들이기.
- [ ] **D-3. 원본 HR_AX.md는 그대로 두기** — 치환은 실습 출력·여정 로그 쪽에만 적용.

---

## 완료 확인

위 A·D가 전부 체크되면 Claude Code에 **"Day 2 시작"** 이라고 입력해 daily-companion을 호출한다.
B·C는 선택/기완료 항목.
