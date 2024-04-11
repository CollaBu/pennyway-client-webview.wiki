## GitHub Flow

<div align="center">
<img src="https://github.com/CollaBu/pennyway-client-webview/assets/44726494/f48b9a51-50df-4bdf-9079-145ac6215993" width="640" />
</div>

- main 브랜치 (default)
  - main 브랜치는 **배포 가능한 상태**만을 관리하는 브랜치
  - 배포 가능한 상태의 코드만을 관리하는 프로덕션용 브랜치
  - PM(양재서)의 승인 후 병합 가능
    - 기능 추가와 관련된 PR에 대해 **반드시 리뷰어** 등록
    - **MVP release 이후에는 모든 PR**에 대해 리뷰어 등록

- 작업 브랜치

  - 티켓이 포함된 작업은 `{티켓번호}-{브랜치명}`로 브랜치 명을 작성한다.
    - `feat/{티켓번호}-{브랜치명}`: 신규 기능 개발 시 브랜치명
    - `fix/{티켓번호}-{브랜치명}`: 수정 작업 시 브랜치명
    - `refactor/{티켓번호}-{브랜치명}`: 리팩토링 작업 시 브랜치명
    - `hotfix/{티켓번호}-{브랜치명}`: 빠르게 수정해야 하는 버그 조치 시 브랜치명
  - 티켓이 포함되지 않은 작업은 명확한 `브랜치명`을 작성한다.
    - `fix/{브랜치명}`
    - `hotfix/{브랜치명}`

## Pull Request Title Convention

- Document(📋): 문서 작업을 진행하였을 경우 ex) 📋 React 버전 업데이트
- Setting(⚙️): 세팅과 작업을 진행하였을 경우 ex) ⚙️ CI/CD 파이프라인 구축
- Feature(✨): 새로운 기능을 추가하였을 경우 ex) ✨ 피드 메인 페이지 UI 구축 및 API 연결
- Fix(🛠️): 어떠한 기능에 대한 수정을 하였을 경우 ex) 🛠️ 피드 메인 API 로직 수정
- UI(🎨): UI 작업만을 진행하였을 경우 ex) 🎨 피드 메인 페이지 UI 추가/수정
- Feedback(💻): 스프린트 시연간에 있었던 피드백을 반영하는 경우 ex) 💻 피드 메인 페이지 피드백 반영
- Refactor(⚡): 리팩토링하였을 경우 ex) ⚡ 피드 관련 API 로직 리팩토링