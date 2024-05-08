| 기능           | 메서드 | URI                             | 비고 |
| :------------- | :----: | :------------------------------ | :--: |
| 댓글 조회      |  GET   | /feeds/{feed_id}/comments       |  ✅  |
| 댓글 작성      |  POST  | /feeds/{feed_id}/comments       |  ✅  |
| 댓글 개수 조회 |  GET   | /feeds/{feed_id}/comments/count |  ✅  |

### 1️⃣ 댓글 조회

```typescript
interface Request {
  uri: "/feeds/{feed_id}/comments?page={}&count={}";
  method: "GET";
  query: {
    page: string; // default = 1
    count: string; // default = 10
  }
  body {}
}

interface Response {
  code: "2000";
  data: {
    comments: Comment[]; // 0️⃣ Comment
    currentPageNumber: number; // 현재 페이지의 수
    pageSize: number; // 페이지 크기
    numberOfElements: number; // 실제 데이터의 수
    hasNext: boolean; // 다음 존재하는지
  };
}
```

### 2️⃣ 댓글 작성

```typescript
interface Request {
  uri: "/feeds/{feed_id}/comments";
  method: "POST";
  body: {
    content: string;
  };
}

interface Response {
  code: "2000";
  data: {};
}
```

### 3️⃣ 댓글 개수 조회

```typescript
interface Request {
  uri: "/feeds/{feed_id}/comments/count";
  method: "GET";
  body: {};
}

interface Response {
  code: "2000";
  data: {
    totalCount: number;
  };
}
```