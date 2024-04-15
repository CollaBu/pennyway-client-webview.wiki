| 기능             | 메서드 | URI                       | 비고 |
| :--------------- | :----: | :------------------------ | :--: |
| 피드 목록 조회   |  GET   | /feeds                    |  ⚠️  |
| 피드 작성        |  POST  | /feeds                    |  ⚠️  |
| 피드 상세        |  GET   | /feeds/{feed_id}          |  ⚠️  |
| 피드 수정        |  PUT   | /feeds/{feed_id}          |  ⚠️  |
| 피드 삭제        | DELETE | /feeds/{feed_id}          |  ⚠️  |
| 피드 신고        |  POST  | /feeds/{feed_id}/report   |  ⚠️  |
| 북마크 여부 확인 |  GET   | /feeds/{feed_id}/bookmark |  ⚠️  |

### 1️⃣ 피드 목록 조회

```typescript
interface Request {
  uri: "/feeds?page=";
  method: "GET";
  query: {
    page: string; // default = 1
  };
  body: {};
}

interface Response {
  code: "2000";
  data: {
    feeds: Feed[]; // 0️⃣ Feed
    currentPageNumber: number; // 현재 페이지의 수
    pageSize: number; // 페이지 크기
    numberOfElements: number; // 실제 데이터의 수
    hasNext: boolean; // 다음 존재하는지
  };
}
```

### 2️⃣ 피드 작성

```typescript
interface Request {
  uri: "/feeds";
  method: "POST";
  body: {
    title: string;
    content: string;
    images: Image[];
    scope: "public" | "friend" | "private";
  };
}

interface Response {
  code: "2000";
  data: {};
}
```

### 3️⃣ 피드 상세

```typescript
interface Request {
  uri: "/feeds/feed_id";
  method: "GET";
  body: {};
}

interface Response {
  code: "2000";
  data: {
    feed: Feed; // 0️⃣ Feed
  };
}
```

### 4️⃣ 피드 수정

```typescript
interface Request {
  uri: "/feeds/{feed_id}";
  method: "PUT";
  body: {
    title: string;
    content: string;
    images: Image[];
    scope: "public" | "friend" | "private";
  };
}

interface Response {
  code: "2000";
  data: {};
}
```

### 5️⃣ 피드 삭제

```typescript
interface Request {
  uri: "/feeds/{feed_id}";
  method: "DELETE";
  body: {};
}

interface Response {
  code: "2000";
  data: {};
}
```

### 6️⃣ 피드 신고

```typescript
interface Request {
  uri: "/feeds/{feed_id}/report";
  method: "POST";
  body: {
    category: string;
    content: string;
    isBlind: boolean;
  };
}

interface Response {
  code: "2000";
  data: {};
}
```

### 7️⃣ 북마크 여부 확인

```typescript
interface Request {
  uri: "/feeds/{feed_id}/bookmark";
  method: "GET";
  body: {};
}

interface Response {
  code: "2000";
  data: {
    isBookmark: boolean;
  };
}
```
