게시글 API 명세 페이지입니다.
## 게시판 별 게시글 다건 조회
### request
```
GET api/v1/boards/{boardId}/posts?page=&size=
```
### response
```

```
## 핫 게시판 게시글 다건 조회
### request
```
GET api/v1/posts/hot?page=&size=
```
### response
```

```
## 베스트 게시판 게시글 다건 조회
### request
```
GET api/v1/posts/best?page=&size=
```
### response
```

```
## 내가 쓴 글 조회
### request
```
GET api/v1/my/posts
```
### response
```

```
## 내가 댓글 단 글 조회
### request
```
GET api/v1/my/commentposts
```
### response
```

```
## 게시글 단건 조회
### request
```
GET api/v1/posts/{postId}
```
### response
```
SUCCESS 200
{
  message : "조회 성공"
  data : {
    post_id : 1,
    board : {
      board_id : 1,
      name : "자유게시판"
    },
    user : {
      user_id : 1,
      nickname : "익명7"
    },
    title : "제목",
    content : "내용",
    isAnonymous : true //없어도 되나?,
    comments : [
      {
        user : {
          user_id : 2,
          user_name : "익명6"
        },
        content : "댓글 내용",
        isDelete : false,
        isAnonymous : true
      },
    ]
  }
}
```
## 게시글 생성
### request
```
POST api/v1/boards/{boardId}/posts

{
  title : "제목",
  content : "내용",
  isAnonymous : true
}
```
### response
```
SUCCESS 201
{
  message : "생성 완료",
  data : {
    post_id : 2
  }
}
```
## 게시글 수정
### request
```
PATCH api/v1/boards/{boardId}/posts/{postId}

{
  title : "제목",
  content : "내용"
}
```
### response
```
SUCCESS 200
{
  message : "수정 완료",
  data : {
    post_id : 2
  }
}
```
## 게시글 삭제
### request
```
DELETE api/v1/boards/{boardId}/posts/{postId}
```
### response
```
SUCCESS 200
{
  message : "삭제 완료"
}
```
## 게시글 검색
### request
```
GET api/v1/posts?keyword=&page=&size=
```
### response
```

```
## 게시글 좋아요
### request
```
POST api/v1/posts/{postId}/like
```
### response
```
SUCCESS 200
{
  message : "좋아요 취소"
}
```
```
SUCCESS 201
{
  message : "좋아요"
}
```