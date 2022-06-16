# API 명세 페이지입니다.
## 게시글 API
### 게시판 별 게시글 다건 조회
- url
```
GET api/v1/boards/{boardId}/posts?page=&size=
```
- response
```

```
### 게시글 단건 조회
- url
```
GET api/v1/posts/{postId}
```
- response
```

```
### 게시글 생성
- url
```
POST api/v1/boards/{boardId}/posts
```
- request
```
{
  title : "제목"
  content : "내용"
  isAnonymous : true
}
```
- response
```
```
### 게시글 수정
- url
```
PATCH api/v1/boards/{boardId}/posts/{postId}
```
- request
```
{
  title : "제목"
  content : "내용"
}
```
- response
```
```
### 게시글 삭제
- url
```
DELETE api/v1/boards/{boardId}/posts/{postId}
```
- response
```
```
