| 기능             | 메서드 | URI                    | 비고 |
| :--------------- | :----: | :--------------------- | :--: |
| 피드 숨기기      |  PUT   | /feeds/{feed_id}/hides |  ✅  |
| 피드 숨기기 취소 | DELETE | /feeds/{feed_id}/hides |  ✅  |

### 1️⃣ 피드 숨기기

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

### 2️⃣ 피드 숨기기 취소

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
