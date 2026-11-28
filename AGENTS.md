# AGENTS.md

AI 코딩 도구(Claude, Codex, Gemini 등)가 이 저장소에서 작업할 때 따르는 규칙입니다.

## 커밋 작성자

이 저장소의 모든 커밋은 아래 작성자로 기록합니다.

- 이름: `liha4math`
- 이메일: `349883694+liha4math@users.noreply.github.com`

작업 환경의 기본 git 설정(예: `Claude <noreply@anthropic.com>`)을 그대로 쓰지 않습니다.
첫 커밋 전에 저장소 폴더에서 아래 명령을 실행하고, 결과를 확인한 뒤 커밋합니다.

```bash
git config user.name "liha4math"
git config user.email "349883694+liha4math@users.noreply.github.com"
git config user.name && git config user.email   # 위 두 값이 나오는지 확인
```

- 과거 커밋의 작성자는 바꾸지 않습니다(기록 재작성·force push 금지).
- 개인 Gmail 주소를 커밋에 적지 않습니다. 위 GitHub 비공개 주소만 씁니다.

## 학생 가입·로그인 (2026-11-28~ 가상 정보 방식)

- 학생은 실명·학번·생년월일 없이 **랜덤 이름 · 학년(중1~고3) · 새 이름 반 · 비밀번호**로 가입합니다. 실명이나 학번을 받는 칸, 저장 항목, 로그를 다시 만들지 않습니다.
- 아래 파일은 Func·Props·Prime·Rational **네 저장소에서 똑같아야** 합니다. 한쪽을 고치면 나머지 세 곳에 그대로 복사합니다.
  - `firestore.rules`, `src/utils/studentIdentity.ts`(+테스트), `src/utils/studentAccount.ts`, `src/utils/legacyCleanup.ts`, `src/utils/passwordCore.ts`(+테스트), `src/utils/authLogic.ts`(+테스트), `src/utils/auditLogger.ts`, `src/utils/studentDraft.ts`(+테스트), `src/components/StudentPortal.tsx`, `src/components/StudentRegistrationPanel.tsx`, `src/components/LegacyRecordsPanel.tsx`, `src/main.tsx`
  - 사이트마다 다른 부분(제목, 첫 활동지 형식)은 `src/components/AuthGateView.tsx`에서 props로 넘깁니다.
- 가입 문서 키는 `v2_{이름}`이고 `schema: 2`입니다. 예전 방식 문서(키 `stu_…`)와 이전기록(`legacy_…`)은 학생이 열 수 없어야 합니다 — 보안 규칙의 `isV2Doc` 검사를 지우지 않습니다.
- 반 키는 `년도|학년|반이름`입니다(`classLessonAccess.ts`의 `makeClassKey`).
