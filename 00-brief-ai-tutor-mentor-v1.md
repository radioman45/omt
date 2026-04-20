# 브리프 — 1on1 AI 학습 튜터·멘토 구축

**영역**: 개인
**작성일**: 2026-04-20
**버전**: v1 (대화 v4 최종)

---

## 1. 과제 정의

- **과제명**: 1on1 AI 학습 튜터·멘토 구축 (AI 초보 → 전문가 성장 경로 동반)
- **Input**: 학습자 프로필(HR·40대·문과·하루 2시간) + 2개 레포(ai-engineering-from-scratch·DeepTutor, 경로 지도) + HR_AX.md(적용 소재) + 원글 3원칙
- **Output**: 3종 도구 역할 분리 세팅
  · Claude Project = 지휘탑·멘토 (여정 기록, 다음 단계 제안, 맞춤 피드백)
  · DeepTutor = 교재 학습 (개념 이해·문제 풀이·시험)
  · Claude Code 또는 Codex = 실습 (코드 작성·디버깅)
- **Done 기준**: 3종 세팅 완료 + 7일 실주행에서 매일 2시간 루틴이 붙는지 확인, 문제점 1회 조정 후 종료

## 2. 5단계 매뉴얼

### Clarify
영역·프로필·커리큘럼 순서·도구 3종 분리·Done 기준 확정. 첫주 HR 적용 과제는 Day 1 Claude Code 세션에서 HR_AX.md 기반 티키타카로 결정.

### Context Gather
- 경로 지도: github.com/rohitg00/ai-engineering-from-scratch
- 교재 튜터: github.com/HKUDS/DeepTutor
- 적용 소재: HR_AX.md (Claude Code 프로젝트 폴더)
- 참고: github.com/ndpvt-web/deeptutor-claude-skill
- 원글 3원칙: 필요한 순간에 / 자료·코딩 분리 / 강의 1개 = 결과물 1개

### Plan
Day 1: Project 생성(프로필·커리큘럼 맵·멘토 프롬프트·여정 로그·결과물 인덱스) → DeepTutor 설치 → Claude Code/Codex 폴더에 HR_AX.md 배치.
Day 2-7: 매일 2시간. 학습 여정은 Project 로그에 기록.

### Generate
3종 도구 각자 역할대로. Project가 여정의 "기억·동반자" 역할, DeepTutor가 "교재 해설자", Claude Code/Codex가 "실습 파트너".

### Evaluate
7일 후: 루틴 유지 / 3종 핸드오프 자연스러움 / 멘토 응답 품질 / 결과물 1개 이상 산출 여부.

## 3. 제약사항

- 민감정보: HR_AX.md 활용 시 실데이터·실명·평가·급여는 가상 치환
- 포맷: 한국어 우선, 영어 원문 필요 시 병기
- 도구 범위: 초기 3종 고정, 2개월간 추가 금지
- API 비용: DeepTutor OpenAI 키 발생
- 원칙: 강의 1개 종료 시 실물 결과물 1개 산출 (learning-by-doing)
- 고급 파트 공백은 본인이 학습하며 채움 (리포 미완성을 결함으로 보지 않음)
- 금지: Day 1 이후 세팅 변경, 첫주 과제 사전 확정

## 4. 포인터

- ai-engineering-from-scratch: github.com/rohitg00/ai-engineering-from-scratch
- DeepTutor: github.com/HKUDS/DeepTutor
- DeepTutor Claude 스킬판: github.com/ndpvt-web/deeptutor-claude-skill
- HR_AX.md: Claude Code 프로젝트 폴더
- 커리큘럼 역순 Phase: 10(프롬프트)·11(RAG)·14(에이전트)·15(MCP)
- 하네스: 프로젝트 내 `00-harness-5steps.md`
