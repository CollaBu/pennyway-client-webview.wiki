## 커밋 메시지 형식

```
<type>: <subject>
<BLANK LINE>
<body>
<BLANK LINE>
<footer>
```

### 0. 모든 커밋 메시지는 한글로 작성해주세요.

### 1. 제목은 최대 50자로 입력해주세요.

### 2. type 규칙

- 타입은 아래 중 하나를 선택해주세요.
   - feat (feature)
   - fix (bug fix)
   - docs (documentation)
   - style (formatting, missing semi colons, ...)
   - refactor
   - test (when adding missing test)
   - chore (maintain)

### 3. subject 규칙

- 명령형과 현재형을 사용해서 작성해주세요.
   - ✅ feat: 사용자 로그인
   - ❌ feat: 사용자 로그인 추가 예정입니다.
- 행위 자체만을 작성해주세요.
   - ✅ feat: ModalOverlay 컴포넌트 구현
   - ❌ feat: 상위요소가 Modal에 영향을 미치지 않도록 ModalOverlay 컴포넌트 구현

### 4. body 규칙

- 명령형과 현재형을 사용해서 작성해주세요.
- 변화에 대한 동기와 이전과 행동과의 대조를 작성해주세요.

### 5. footer 규칙
- Library Deprecated로 인한 BreakChange의 경우 다음과 같이 작성해주세요.

```
Breaks $browser.onHashChange, which was removed (use onUrlChange instead)
```
   
- Zira 보드에 업데이트 된 이슈 번호를 다음과 같이 작성해주세요.

```
// 단일 작업의 경우
Closes #123

// 다중 작업의 경우
Closes #123, #124, #225
```

## 커밋 메시지 예시

```
feat: onUrlChange event

Added new event to $browser:
- forward popstate event if available
- forward hashchange event if popstate not available
- do polling when neither popstate nor hashchange available

Breaks $browser.onHashChange, which was removed (use onUrlChange instead)
```

```
feat(directive): ng:disabled, ng:checked, ng:multiple, ng:readonly, ng:selected

New directives for proper binding these attributes in older browsers (IE).
Added coresponding description, live examples and e2e tests.

Closes #351
```

- Reference: https://gist.github.com/stephenparish/9941e89d80e2bc58a153