### 📌 API Specifation Table

- [[Feed API Specification]]
- [[Comment API Specification]]
- [[Like API Specification]]
- [[User API Specification]]

### 0️⃣ 타입 정의

```typescript
interface Image {
  id: number;
  imageUrl: string;
}

interface Feed {
  id: number;

  user: {
    id: number;
    profileImage: string;
    name: string;
  };

  title: string;
  content: string;
  images: Image[];

  likeCount: number;
  commentCount: number;

  isLike: boolean;
  isBookmark: boolean;

  createdAt: string;
  updatedAt: string;
}

interface Comment {
  id: number;

  user: {
    id: number;
    profileImage: string;
    name: string;
  };

  content: string;

  createdAt: string;
  updatedAt: string;
}

interface User {
  id: number;
  profileImage: string;
  name: string; 
  content: string;

  feedCount: number;
  followingCount: number;
  followerCount: number;
}

interface ProfileFeed {
  id: number; 
  title: string;
  content: string;
  thubnailImage: string;

  likeCount: number;
  commentCount: number;
};

interface Relationship {
  relationshipStatus: 'self' | 'following' | 'none' | 'pending';
}
```