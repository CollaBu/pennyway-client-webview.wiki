## 피드

- ✅: 확인 완료
- ⚠️: 대기 상태
- ❌: 논의 필요

|       기능        | 메서드 | URI                     | 비고 |
| :---------------: | :----: | :---------------------- | :--: |
|  피드 목록 조회   |  GET   | /feeds                  |  ⚠️  |
|     피드 작성     |  POST  | /feeds                  |  ⚠️  |
|     피드 상세     |  GET   | /feeds/{feed_id}        |  ⚠️  |
|     피드 수정     |  PUT   | /feeds/{feed_id}        |  ⚠️  |
|     피드 삭제     | DELETE | /feeds/{feed_id}        |  ⚠️  |
|    피드 좋아요    |  POST  | /feeds/{feed_id}/like   |  ⚠️  |
|     피드 신고     |  POST  | /feeds/{feed_id}/report |  ⚠️  |
| preSignedURL 요청 |  POST  | .                       |  ❌  |
| S3 이미지 업로드  |  POST  | .                       |  ❌  |
|  S3 이미지 제거   | DELETE | .                       |  ❌  |

### 0️⃣ 타입 정의

```typescript
interface Feed {
  id: string | number; // 🚨 질문 리스트 2

  user: {
    id: string | number; // 🚨 질문 리스트 2
    profile_image: string;
    name: string;
    relationship_status: "self" | "following" | "none"; // 🚨 질문 리스트 3
  };

  title: string;
  content: string;
  images: string[];

  like_count: number;
  comment_count: number;

  is_like: boolean;
  is_bookmark: boolean;

  updated_at: string;
}

interface Comment {
  id: string | number; // 🚨 질문 리스트 2

  user: {
    id: string | number; // 🚨 질문 리스트 2
    profile_image: string;
    name: string;
    relationship_status: "self" | "following" | "none"; // 🚨 질문 리스트 3
  };

  content: string;
  updated_at: string;
}
```

### 1️⃣ 피드 목록 조회

```typescript
interface Request {
  uri: "/feeds";
  method: "GET";
  query: {
    feed_id: number | string;
  };
  body: {};
}

interface Response {
  code: "2000";
  data: {
    domains: Feed[]; // 0️⃣ Feed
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
    images: string[];
    scope: "public" | "friends" | "private";
  };
}

interface Response {
  code: "2000";
  data: {
    // 🚨 질문 리스트 1
  };
}
```

### 3️⃣ 피드 상세

```typescript
interface Request {
  uri: "/feeds?feed_id={feed_id}";
  method: "GET";
  query: {
    feed_id: string | number; // 🚨 질문 리스트 2
  };
  body: {};
}

interface Response {
  code: "2000";
  data: {
    domain: {
      feed: Feed; // 0️⃣ Feed
      comments: Comment[]; // 0️⃣ Comment
    };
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
    images: string[];
    scope: "public" | "friends" | "private"; // 🚨 질문 리스트 4
  };
}

interface Response {
  code: "2000";
  data: {
    // 🚨 질문 리스트 1
  };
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
  data: {
    // 🚨 질문 리스트 1
  };
}
```

### 6️⃣ 피드 좋아요

```typescript
interface Request {
  uri: "/feeds/{feed_id}/like";
  method: "POST";
  body: {};
}

interface Response {
  code: "2000";
  data: {
    // 🚨 질문 리스트 1
  };
}
```

### 7️⃣ 피드 신고

```typescript
interface Request {
  uri: "/feeds/{feed_id}/report";
  method: "POST";
  body: {
    select: string; // 🚨 질문 리스트 5
    content: string; // 🚨 질문 리스트 6
    is_blind: boolean;
  };
}

interface Response {
  code: "2000";
  data: {
    // 🚨 질문 리스트 1
  };
}
```

## 유저

|        기능        | 메서드 | URI                     | 비고 |
| :----------------: | :----: | :---------------------- | :--: |
|    팔로우 요청     |  POST  | /users/{user_id}/follow |  ⚠️  |
|    사용자 검색     |  GET   | /users                  |  ⚠️  |
| 사용자 프로필 조회 |  GET   | /users/{user_id}        |  ⚠️  |

- ✅: 확인 완료
- ⚠️: 대기 상태
- ❌: 논의 필요

### 0️⃣ 타입 정의
```typescript
interface User {
  id: number;
  profile_image: string;
  name: string; 
  content: string;
  relationship_status: "self" | "following" | "none"; // 🚨 질문 리스트 3
}

interface Feed {
  id: string | number; // 🚨 질문 리스트 2
  title: string;
  content: string;
  thubnail_image: string;

  like_count: number;
  comment_count: number;
};

```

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
    // 🚨 질문 리스트 1
  };
}
```

### 2️⃣ 사용자 검색

우선 모든 입력으로 진행, 추후 쓰로틀링 / 디바운스 도입 가능

```typescript
// 일반 사용자 검색
interface Request {
  uri: "/search/users?q=";
  method: "GET"
  query:{
    q: number;
  }
  body: {};
}

interface Response {
  code: "2000";
  data:{
    users: User[] // 0️⃣ User
  }
}

// 좋아요 사용자 검색
interface Request {
  uri: "/search/like?q=";
  method: "GET"
  query:{
    q: number;
  }
  body: {};
}

interface Response {
  code: "2000";
  data:{
    users: User[] // 0️⃣ User
  }
}


// request
// 사용자 + (게시물 검색 - 추후 등록된다면)
`/search/top?q=${}`

// (게시물 검색 - 추후 등록된다면)
`/search/posts?q=${}`

```

### 3️⃣ 사용자 프로필 조회
```tsx
interface Request {
  uri: '/users/{user_id}?page=';
  method: 'GET';
  query: {
    page: string; // default = 1
  };
  body: {};
}

interface Response {
  code: "2000";
  data : {
    user: User; // 0️⃣ User
    next: string | null; // 다음 페이지에 대한 링크 ex) /feeds?page=2
    feeds: Feed[]; // 0️⃣ Feed
  }
}
```

## 🚨 질문 리스트

1. 작성 완료, 좋아요 성공, 신고 성공에 대한 응답 데이터는 무엇으로 설정해야 하나요?
2. 게시물, 유저와 같은 고유 Id 타입 확정 필요 (`string` vs `bigint`)
   - 유저 ID는 정수로 할 듯
3. 팔로우 여부와 자기 게시물 여부에 대한 여부 체킹에 대한 방법
   - 변수 하나로 체크하는 방법
     `relationship_status: 'self' | 'following' | 'none'`
   - 변수 두개로 체크하는 방법
     `is_follow: boolean`
     `is_self_feed: boolean`
4. 공개 범위 변수 명 어떤 걸로 정의하는게 좋을까
5. 신고하기 사유에 대한 변수명과 타입을 어떻게 설정하는 것이 좋을까?
6. 신고하기 내용에 대한 변수명을 뭐로 설정하는 것이 좋을까?