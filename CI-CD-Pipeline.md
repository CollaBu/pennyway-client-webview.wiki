### 1. 지속적 통합(Continuous Integration)

<img src="https://github.com/CollaBu/pennyway-client-webview/assets/44726494/58e01b9c-c38b-4287-81e2-08e285d3001f" alt="pennyway_ci_pipeline" width="640" />

1. Pull Request on develop branch
2. Github Actions와 AWS Amplify가 실행됩니다.
   - `test.yml` workflow에 등록된 lint와 test를 진행합니다.
   - AWS Amplify가 Pull Request 요청에 대한 Web Preview URL을 댓글로 제공합니다.
3. 2번 단계가 성공적으로 완료될 시, 코드 리뷰를 진행합니다.

### 2. 지속적 배포(Continuous Deployment)

<img src="https://github.com/CollaBu/pennyway-client-webview/assets/44726494/6342244a-4bd8-4b4b-abb9-ed8d0e8c09ac" alt="pennyway_cd_pipeline" width="640" />

1. Merge on develop branch
2. Github Actions 실행
   - `deploy.yml`에 등록된 workflow를 실행합니다.
   - docker에 `pennyway/pennyway-webview`에 이미지를 업로드합니다.
   - docker hub에 pennyway/pennyway-webview 이미지를 push합니다.
   - 기존에 docker container에서 동작하고 있었던, webview container를 중지합니다.
   - 기존에 있던 AWS EC2 서버에 등록된 이미지를 제거하고, docker hub에 등록된 pennyway/pennyway-webview 이미지를 pull합니다.
   - AWS EC2 서버에 등록된 최신 버전의 이미지를 실행합니다.