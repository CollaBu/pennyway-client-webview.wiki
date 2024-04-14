## API Specifation Table

|       기능        | 메서드 | URI                     | 비고 |
| :---------------: | :----: | :---------------------- | :--: |
|  피드 목록 조회   |  GET   | /feeds                  |  ⚠️  |
|     피드 작성     |  POST  | /feeds                  |  ⚠️  |
|     피드 상세     |  GET   | /feeds/{feed_id}        |  ⚠️  |
|     피드 수정     |  PUT   | /feeds/{feed_id}        |  ⚠️  |
|     피드 삭제     | DELETE | /feeds/{feed_id}        |  ⚠️  |
|    피드 좋아요    |  POST  | /feeds/{feed_id}/like   |  ⚠️  |
|     피드 신고     |  POST  | /feeds/{feed_id}/report |  ⚠️  |
| preSignedURL 요청 |   .    | .                       |  ❌  |
| S3 이미지 업로드  |   .    | .                       |  ❌  |
|  S3 이미지 제거   |   .    | .                       |  ❌  |
|    팔로우 요청     |  POST  | /users/{user_id}/follow |  ⚠️  |
|    사용자 검색     |  GET   | /users                  |  ⚠️  |
| 사용자 프로필 조회 |  GET   | /users/{user_id}        |  ⚠️  |

- ✅: 확인 완료
- ⚠️: 대기 상태
- ❌: 논의 필요

---

1. [Feed API Specifiation](https://github.com/CollaBu/pennyway-client-webview/wiki/Feed-API-Specification)
2. [User API Specifiation](https://github.com/CollaBu/pennyway-client-webview/wiki/User-API-Specification)