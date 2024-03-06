## GitHub branch 전략

<div align="center">
<img src="https://github.com/CollaBu/pennyway-client-webview/assets/44726494/063019a2-83df-4eb0-98a3-aab14b090316" width="640" />
</div>

- main: 라이브 서버에 제품으로 **출시**되는 브랜치
- develop: 다음 출시 버전을 대비하여 **개발**하는 브랜치
- feature: **추가 기능 개발** 브랜치. develop 브랜치의 하위 브랜치로 생성된다.
- release: **다음 버전 출시**를 준비하는 브랜치. develop 브랜치를 release 브랜치로 옮긴 후 QA, 테스트를 진행하고 master 브랜치로 merge한다.
- hotfix: master 브랜치에서 발생한 **버그를 수정**하는 브랜치

### 메인 브랜치

메인 브랜치는 **main 브랜치**와 **develop 브랜치** 두 종류를 의미

- main 브랜치는 **배포 가능한 상태**만을 관리하는 브랜치
- develop 브랜치는 다음에 **배포할 것을 개발**하는 브랜치

develop 브랜치는 통합 개발 브랜치의 역할을 하며, 이 브랜치를 기반으로 개발을 진행한다.

### 보조 브랜치

보조 브랜치는 develop 브랜치 하위 **feature 브랜치**를 말한다.

- 가지가 뻗어나오는 곳: develop
- 뻗어나갔던 가지가 다시 합쳐지는 곳: develop
- 이름 설정
   - 보조 브랜치명은 feature/(기능요약) 형식으로 작성한다.
   - 이슈 추적을 진행해야 한다면, feature/{issue-number}-{feature-name} 형식으로 작성한다.
- **새로운 기능**을 추가할 때 사용한다.

보조 브랜치는 **기능을 다 완성할 때까지 유지하고, 다 완성되면 develop 브랜치로 merge하고, 결과가 좋지 못한 경우 버린다.**

### 릴리즈 브랜치 (release branch)

릴리즈 브랜치는 **배포를 위한 최종적인 버그 수정** 등의 개발을 수행하는 브랜치를 의미한다.

- 가지가 뻗어나는 곳: develop
- 뻗어나갔던 가지가 다시 합쳐지는 곳: develop, main
- 이름 설정: release-{epic-number}
- 새로운 **제품을 배포**하고자 할 때 사용하는 가지이다.

**해당 프로젝트에서는, 에픽 단위의 기능이 merge 되었다면 QA를 위해 develop 브랜치에서부터 release 브랜치를 생성한다.**

**배포 가능한 상태가 되면 main 브랜치로 병합시키고, 출시된 main 브랜치에 대한 버전 태그(ex, v0.1, v0.2, v1.0)를 추가한다.**

### 핫픽스 브랜치 (hotfix branch)

핫픽스 브랜치는 **배포한 버전에서 긴급하게 수정**할 필요가 있을 때 main 브랜치에서 분리하는 브랜치를 말한다.

- 가지가 뻗어나오는 곳: main
- 뻗어나갔던 가지가 다시 합쳐지는 곳: develop, main
- 이름 설정: hotfix-{issue-number}

## GitHub Flow

<div align="center">
<img src="https://github.com/CollaBu/pennyway-client-webview/assets/44726494/f48b9a51-50df-4bdf-9079-145ac6215993" width="640" />
</div>

- main -> 배포 버전 (PM - 양재서 승인 후 병합 가능)
- develop -> 개발 버전 (팀원 중 한 명 이상에게 리뷰받은 후 승인 후 병합 가능)