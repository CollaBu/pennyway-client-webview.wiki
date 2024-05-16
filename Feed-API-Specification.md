| 기능             | 메서드 | URI                      | 비고 |
| :--------------- | :----: | :----------------------- | :--: |
| 피드 목록 조회   |  GET   | /feeds                   |  ✅  |
| 피드 작성        |  POST  | /feeds                   |  ❌  |
| 피드 상세        |  GET   | /feeds/{feed_id}         |  ❌  |
| 피드 수정        |  PUT   | /feeds/{feed_id}         |  ❌  |
| 피드 삭제        | DELETE | /feeds/{feed_id}         |  ❌  |
| 피드 신고        |  POST  | /feeds/{feed_id}/reports |  ✅  |
| 피드 숨기기      |  PUT   | /feeds/{feed_id}/hides   |  ✅  |
| 피드 숨기기 취소 | DELETE | /feeds/{feed_id}/hides   |  ✅  |

### 1️⃣ 피드 목록 조회

```typescript
interface Request {
  uri: '/feeds?page={}&count={}';
  method: 'GET';
  query: {
    page: string; // default = 1
    count: string; // default = 10
  };
  body: {};
}

interface Response {
  code: '2000';
  data: {
    feeds: Feed[]; // 0️⃣ Feed
    currentPageNumber: number; // 현재 페이지의 수
    pageSize: number; // 페이지 크기
    numberOfElements: number; // 실제 데이터의 수
    hasNextPage: boolean; // 다음 존재하는지
  };
}
```

### 2️⃣ 피드 작성

```typescript
interface Request {
  uri: '/feeds';
  method: 'POST';
  body: {
    content: string;
    images: string[];
    scope: 'public' | 'friend' | 'private';
  };
}

interface Response {
  code: '2000';
  data: {};
}
```

### 3️⃣ 피드 상세

```typescript
interface Request {
  uri: '/feeds/feed_id';
  method: 'GET';
  body: {};
}

interface Response {
  code: '2000';
  data: {
    feed: Feed; // 0️⃣ Feed
  };
}
```

### 4️⃣ 피드 수정

```typescript
interface Request {
  uri: '/feeds/{feed_id}';
  method: 'PUT';
  body: {
    content: string;
    images: string[];
    scope: 'public' | 'friend' | 'private';
  };
}

interface Response {
  code: '2000';
  data: {};
}
```

### 5️⃣ 피드 삭제

```typescript
interface Request {
  uri: '/feeds/{feed_id}';
  method: 'DELETE';
  body: {};
}

interface Response {
  code: '2000';
  data: {};
}
```

### 6️⃣ 피드 신고

```typescript
interface Request {
  uri: '/feeds/{feed_id}/reports';
  method: 'POST';
  body: {
    category: string;
    content: string;
    isBlind: boolean;
  };
}

interface Response {
  code: '2000';
  data: {};
}
```

### 7️⃣ 피드 숨기기

```typescript
interface Request {
  uri: '/feeds/{feed_id}/hides';
  method: 'PUT';
  body: {};
}

interface Response {
  code: '2000';
  data: {
    isHidden: boolean;
  };
}
```

### 8️⃣ 피드 숨기기 취소

```typescript
interface Request {
  uri: '/feeds/{feed_id}/hides';
  method: 'DELETE';
  body: {};
}

interface Response {
  code: '2000';
  data: {
    isHidden: boolean;
  };
}
```