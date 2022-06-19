게시글 API 명세 페이지입니다.
## 게시판 별 게시글 다건 조회
### request
```
GET api/v1/boards/{boardId}/posts?page=&size=
```
### response
```
SUCCESS 200
{
  message: "조회 성공",
  data: {
    content: [
      {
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
    ],
  empty: true,
  first: true,
  last: true,
  number: 0,
  numberOfElements: 0,
  pageable: {
    offset: 0,
    pageNumber: 0,
    pageSize: 0,
    paged: true,
    sort: {
      empty: true,
      sorted: true,
      unsorted: true
     },
     unpaged: true
   },
   size: 0,
   sort: {
     empty: true,
     sorted: true,
     unsorted: true
    },
   totalElements: 0,
   totalPages: 0
  }
}
```
## 핫 게시판 게시글 다건 조회
### request
```
GET api/v1/posts/hot?page=&size=
```
### response
```
SUCCESS 200
{
  message: "조회 성공",
  data: {
    content: [
      {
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
    ],
  empty: true,
  first: true,
  last: true,
  number: 0,
  numberOfElements: 0,
  pageable: {
    offset: 0,
    pageNumber: 0,
    pageSize: 0,
    paged: true,
    sort: {
      empty: true,
      sorted: true,
      unsorted: true
     },
     unpaged: true
   },
   size: 0,
   sort: {
     empty: true,
     sorted: true,
     unsorted: true
    },
   totalElements: 0,
   totalPages: 0
  }
}
```
## 베스트 게시판 게시글 다건 조회
### request
```
GET api/v1/posts/best?page=&size=
```
### response
```
SUCCESS 200
{
  message: "조회 성공",
  data: {
    content: [
      {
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
    ],
  empty: true,
  first: true,
  last: true,
  number: 0,
  numberOfElements: 0,
  pageable: {
    offset: 0,
    pageNumber: 0,
    pageSize: 0,
    paged: true,
    sort: {
      empty: true,
      sorted: true,
      unsorted: true
     },
     unpaged: true
   },
   size: 0,
   sort: {
     empty: true,
     sorted: true,
     unsorted: true
    },
   totalElements: 0,
   totalPages: 0
  }
}
```
## 내가 쓴 글 조회
### request
```
GET api/v1/my/posts
```
### response
```
SUCCESS 200
{
  message: "조회 성공",
  data: {
    content: [
      {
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
    ],
  empty: true,
  first: true,
  last: true,
  number: 0,
  numberOfElements: 0,
  pageable: {
    offset: 0,
    pageNumber: 0,
    pageSize: 0,
    paged: true,
    sort: {
      empty: true,
      sorted: true,
      unsorted: true
     },
     unpaged: true
   },
   size: 0,
   sort: {
     empty: true,
     sorted: true,
     unsorted: true
    },
   totalElements: 0,
   totalPages: 0
  }
}
```
## 내가 댓글 단 글 조회
### request
```
GET api/v1/my/commentposts
```
### response
```
SUCCESS 200
{
  message: "조회 성공",
  data: {
    content: [
      {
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
    ],
  empty: true,
  first: true,
  last: true,
  number: 0,
  numberOfElements: 0,
  pageable: {
    offset: 0,
    pageNumber: 0,
    pageSize: 0,
    paged: true,
    sort: {
      empty: true,
      sorted: true,
      unsorted: true
     },
     unpaged: true
   },
   size: 0,
   sort: {
     empty: true,
     sorted: true,
     unsorted: true
    },
   totalElements: 0,
   totalPages: 0
  }
}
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
```
FAILED 400
{
  message: "해당 ID의 게시글이 존재하지 않습니다."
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
```
FAILED 400
{
  message: "게시글 생성에 필요한 항목이 비어있습니다."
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
```
FAILED 400
{
  message: "게시글 수정에 필요한 항목이 비어있습니다."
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
```
FAILED 400
{
  message: "해당 ID의 게시글이 존재하지 않습니다."
}
```
## 게시글 전체 검색
### request
```
GET api/v1/posts?keyword=&page=&size=
```
### response
```
SUCCESS 200
{
  message: "검색 성공",
  data: {
    content: [
      {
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
    ],
  empty: true,
  first: true,
  last: true,
  number: 0,
  numberOfElements: 0,
  pageable: {
    offset: 0,
    pageNumber: 0,
    pageSize: 0,
    paged: true,
    sort: {
      empty: true,
      sorted: true,
      unsorted: true
     },
     unpaged: true
   },
   size: 0,
   sort: {
     empty: true,
     sorted: true,
     unsorted: true
    },
   totalElements: 0,
   totalPages: 0
  }
}
```
## 게시판 게시글 검색
### request
```
GET api/v1/boards/{boardId}/posts?keyword=&page=&size=
```
### response
```
SUCCESS 200
{
  message: "검색 성공",
  data: {
    content: [
      {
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
    ],
  empty: true,
  first: true,
  last: true,
  number: 0,
  numberOfElements: 0,
  pageable: {
    offset: 0,
    pageNumber: 0,
    pageSize: 0,
    paged: true,
    sort: {
      empty: true,
      sorted: true,
      unsorted: true
     },
     unpaged: true
   },
   size: 0,
   sort: {
     empty: true,
     sorted: true,
     unsorted: true
    },
   totalElements: 0,
   totalPages: 0
  }
}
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
  message : "좋아요"
}
```
```
FAILED 400
{
  message: "해당 ID의 게시글이 존재하지 않습니다."
}
```
## 게시글 좋아요 취소
### request
```
DELETE api/v1/posts/{postId}/like
```
### response
```
SUCCESS 200
{
  message : "좋아요 취소"
}
```
```
FAILED 400
{
  message: "해당 ID의 게시글이 존재하지 않습니다."
}
```