|        기능             | 메서드  | URI                     | 비고 |
|:-----------------------:| :----: | :---------------------- | :--: |
|    사용자 조회           |  GET   | /users/{user_id}         |  ✅  |
|  사용자 프로필 피드 조회  |  GET   | /users/{user_id}/feeds?page=  |  ✅  |

### 1️⃣ 사용자 조회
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

### 2️⃣ 사용자 프로필 피드 조회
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