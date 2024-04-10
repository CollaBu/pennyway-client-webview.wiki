## GitHub Flow

<div align="center">
<img src="https://github.com/CollaBu/pennyway-client-webview/assets/44726494/f48b9a51-50df-4bdf-9079-145ac6215993" width="640" />
</div>

- main branch: 라이브 서버에 제품으로 **출시**되는 브랜치(PM 승인 후 병합 가능)
   - main 브랜치는 **배포 가능한 상태**만을 관리하는 브랜치
- 작업 branch: **추가 기능 개발** 브랜치. master 브랜치의 하위 브랜치로 생성된다.
   - (작업)/(이슈번호)-(기능요약)

## Pull Request Title Convention

- Document(📋): 문서 작업을 진행하였을 경우 ex) 📋 React 버전 업데이트
- Setting(⚙️): 세팅과 작업을 진행하였을 경우 ex) ⚙️ CI/CD 파이프라인 구축
- Feature(✨): 새로운 기능을 추가하였을 경우 ex) ✨ 피드 메인 페이지 UI 구축 및 API 연결
- Fix(🛠️): 어떠한 기능에 대한 수정을 하였을 경우 ex) 🛠️ 피드 메인 API 로직 수정
- UI(🎨): UI 작업만을 진행하였을 경우 ex) 🎨 피드 메인 페이지 UI 추가/수정
- Feedback(💻): 스프린트 시연간에 있었던 피드백을 반영하는 경우 ex) 💻 피드 메인 페이지 피드백 반영
- Refactor(⚡): 리팩토링하였을 경우 ex) ⚡ 피드 관련 API 로직 리팩토링