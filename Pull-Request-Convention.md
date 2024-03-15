## GitHub Flow

<div align="center">
<img src="https://github.com/CollaBu/pennyway-client-webview/assets/44726494/f48b9a51-50df-4bdf-9079-145ac6215993" width="640" />
</div>

- master: 라이브 서버에 제품으로 **출시**되는 브랜치(PM 승인 후 병합 가능)
- feature: **추가 기능 개발** 브랜치. master 브랜치의 하위 브랜치로 생성된다.

----

- master 브랜치는 **배포 가능한 상태**만을 관리하는 브랜치
- 보조 브랜치는 master 브랜치 하위 **feature 브랜치**를 말한다.

- 가지가 뻗어나오는 곳: master
- 뻗어나갔던 가지가 다시 합쳐지는 곳: feature
- 이름 설정
   - 보조 브랜치명은 feature/(기능요약) 형식으로 작성한다.
   - 이슈 추적을 진행해야 한다면, feature/{issue-number}-{feature-name} 형식으로 작성한다.
- **새로운 기능**을 추가할 때 사용한다.

보조 브랜치는 **기능을 다 완성할 때까지 유지하고, 다 완성되면 develop 브랜치로 merge하고, 결과가 좋지 못한 경우 버린다.**