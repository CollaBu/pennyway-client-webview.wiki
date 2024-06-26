|        기능             | 메서드  | URI                     | 비고 |
|:-----------------------:| :----: | :---------------------- | :--: |
|       팔로우 요청        |  POST  | /users/{user_id}/follow |  ✅  |
|언팔로우 & 팔로우 요청 취소| DELETE | /users/{user_id}/follow |  ✅  |
|       팔로우 확인        |  GET   | /users/{user_id}/follow |  ✅  |

### 1️⃣ 팔로우 요청
```typescript
interface Request {
  uri: '/users/{user_id}/follow';
  method: 'POST';
  body : {}
}

interface Response {
  code: '2000';
  data: {
    relationshipStatus: "self" | "following" | "none" | "pending";
  };
}
```

### 2️⃣ 언팔로우 & 팔로우 요청 취소
```typescript
interface Request {
  uri: '/users/{user_id}/follow';
  method: 'DELETE';
  body : {}
}

interface Response {
  code: '2000';
  data: {
    relationshipStatus: "self" | "following" | "none" | "pending";
  };
}
```

### 3️⃣ 팔로우 확인
```typescript
interface Request {
  uri: '/users/{user_id}/follow';
  method: 'GET';
  body : {}
}

interface Response {
  code: '2000';
  data: {
    relationshipStatus: "self" | "following" | "none" | "pending";
  };
}
```