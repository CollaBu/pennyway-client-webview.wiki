|        기능             | 메서드  | URI                     | 비고 |
|:-----------------------:| :----: | :---------------------- | :--: |
|       사용자 검색        |  GET   | /users?q=               |  ✅  |
|    좋아요 사용자 검색    |  GET   | /like?q=                 |  ✅  |
- 우선 모든 입력으로 진행, 추후 쓰로틀링 / 디바운스 도입 가능
### 1️⃣ 사용자 검색

```typescript
interface Request {
  uri: "/users?q=";
  method: "GET"
  query:{
    q: string;
  }
  body: {};
}

interface Response {
  code: "2000";
  data:{
    users: User[] // 0️⃣ User
  }
}
```

### 2️⃣ 좋아요 사용자 검색

```typescript
interface Request {
  uri: "/like?q=";
  method: "GET"
  query:{
    q: string;
  }
  body: {};
}

interface Response {
  code: "2000";
  data:{
    users: User[] // 0️⃣ User
  }
}
```