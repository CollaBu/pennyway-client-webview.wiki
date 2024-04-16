|        기능             | 메서드  | URI                     | 비고 |
|:-----------------------:| :----: | :---------------------- | :--: |
|       팔로우 요청        |  POST  | /users/{user_id}/follow |  ✅  |
|언팔로우 & 팔로우 요청 취소| DELETE | /users/{user_id}/follow |  ✅  |
|       팔로우 확인        |  GET   | /users/{user_id}/follow |  ✅  |
|       사용자 검색        |  GET   | /users?q=               |  ✅  |
|    좋아요 사용자 검색    |  GET   | /like?q=                 |  ✅  |
|    사용자 프로필 조회    |  GET   | /users/{user_id}         |  ✅  |
|  사용자 프로필 피드 조회  |  GET   | /users/{user_id}?page=  |  ✅  |

### 1️⃣ 팔로우 요청
```typescript
interface Request {
  uri: '/users/{user_id}/follow';
  method: 'POST';
  body : {}
}

interface Response {
  code: '2000';
  data: {};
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
  data: {};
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

### 4️⃣ 사용자 검색
우선 모든 입력으로 진행, 추후 쓰로틀링 / 디바운스 도입 가능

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

### 5️⃣ 좋아요 사용자 검색
우선 모든 입력으로 진행, 추후 쓰로틀링 / 디바운스 도입 가능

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

### 6️⃣ 사용자 프로필 조회
```typescript
interface Request {
  uri: "/users/{user_id}";
  method: 'GET';
  body: {};
}

interface Response {
  code: "2000";
  data : {
    user: User; // 0️⃣ User
  }
}
```

### 7️⃣ 사용자 프로필 피드
```typescript
interface Request{
  uri: "/users/{user_id}?page=";
  method: "GET";
  query: {
    page: string; // default = 1
  };
}

interface Response {
  code: "2000";
  data : {
    feeds: Feed[]; // 0️⃣ ProfileFeed 
    currentPageNumber: number; // 현재 페이지의 수
    pageSize: number; // 페이지 크기
    numberOfElements: number; // 실제 데이터의 수
    hasNext: boolean; // 다음 존재하는지
  }
}
```