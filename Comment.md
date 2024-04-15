| 기능      | 메서드 | URI                       | 비고 |
| :-------- | :----: | :------------------------ | :--: |
| 댓글 조회 |  GET   | /feeds/{feed_id}/comments |  ⚠️  |
| 댓글 작성 |  POST  | /feeds/{feed_id}/comments |  ⚠️  |

### 1️⃣ 댓글 조회

```typescript
interface Request {
  uri: "/feeds/{feed_id}/comments";
  method: "GET";
  body {}
}

interface Response {
  code: "2000";
  data: {
    commentCount: number;
    comments: Comment[]; // 0️⃣ Comment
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
