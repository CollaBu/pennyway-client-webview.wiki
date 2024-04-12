|        기능        | 메서드 | URI                     | 비고 |
| :----------------: | :----: | :---------------------- | :--: |
|    팔로우 요청     |  POST  | /users/{user_id}/follow |  ⚠️  |
|    사용자 검색     |  GET   | /users                  |  ⚠️  |
| 사용자 프로필 조회 |  GET   | /users/{user_id}        |  ⚠️  |

- ✅: 확인 완료
- ⚠️: 대기 상태
- ❌: 논의 필요

### 팔로우 요청

```typescript
// request
interface Request {
  user_id: number | string;
}

// response: 성공 | 실패 응답 코드
```

### 사용자 검색

쓰로틀링으로 할거냐, 디바운스로 할거냐, 아니면 모든 입력에 대해 검색할 거냐?

```typescript
// request
// 사용자 + (게시물 검색 - 현재는 없지만 추후 등록된다면?)
`/search/top?q=${}`

// (게시물 검색 - 현재는 없지만 추후 등록된다면)
`/search/posts?q=${}`

// 일반 사용자 검색
`/search/users?q=${}`

// 좋아요 사용자 검ㅅ개
`/search/like?q=${}`

// response
interface Response {
    users: User[]
}
```

### 사용자 프로필 조회

```tsx
// request
interface Request {
  user_id: number | string;
}

// respnose
interface Response {
  user: User;
  feeds: Feed[];
  is_follow: boolean; // 팔로우 여부를 user에 넣는게 맞는지, 아니면 분리하는게 맞는지 애매하다!
}
```