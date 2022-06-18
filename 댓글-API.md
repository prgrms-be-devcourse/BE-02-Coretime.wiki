---
Title: 댓글 API
Author: Jung
CreatedDate: 2022.06.16
---

## Table of Contents

- [Table of Contents](#table-of-contents)
- [01. 댓글 생성](#01-댓글-생성)
  - [익명 게시글일 때](#익명-게시글일-때)
    - [부모 댓글 없을 때 Request](#부모-댓글-없을-때-request)
    - [부모 댓글 없을때 Response](#부모-댓글-없을때-response)
    - [부모 댓글 있을 때 Request](#부모-댓글-있을-때-request)
    - [부모 댓글 있을 때 Response](#부모-댓글-있을-때-response)
    - [부모 댓글 없을 때 그리고 익명 아닐때 Request](#부모-댓글-없을-때-그리고-익명-아닐때-request)
    - [부모 댓글 없을때 그리고 익명 아닐때 Response](#부모-댓글-없을때-그리고-익명-아닐때-response)
- [02. 댓글 조회](#02-댓글-조회)
  - [댓글 조회 Request](#댓글-조회-request)
  - [댓글 조회 Response](#댓글-조회-response)
- [03. 댓글 삭제](#03-댓글-삭제)
  - [댓글 삭제 Request](#댓글-삭제-request)
  - [댓글 삭제 Response](#댓글-삭제-response)
- [04. 댓글 좋아요 생성](#04-댓글-좋아요-생성)
  - [댓글 좋아요 생성 Request](#댓글-좋아요-생성-request)
  - [댓글 좋아요 생성 Resposne](#댓글-좋아요-생성-resposne)
- [05. 댓글 좋아요 삭제](#05-댓글-좋아요-삭제)
  - [댓글 좋아요 삭제 Request](#댓글-좋아요-삭제-request)
  - [댓글 좋아요 삭제 Resposne](#댓글-좋아요-삭제-resposne)

## 01. 댓글 생성

</br>

### 익명 게시글일 때

</br>

#### 부모 댓글 없을 때 Request

```json
"method": "POST"
"uri": "/api/v1/board/{id}/posts/{id}/"
"body" : {
    "userId" : 1,
    "postId" : 1,
    "parentId" : null,
    "isPostAnonymous" : true,
    "isCommentAnonymous" : true,
    "content" : "test1"
}

```

</br>

#### 부모 댓글 없을때 Response

```json
HTTP/1.1 201
Location: /api/board/{id}/posts/{id}
Content-Type: application/json

{
  "message" : "댓글 생성 성공",
  "data": {
    "parentId": null,
    "commentId": 1,
    "seq": 1,
    "content": "test1"
  }
}
```

</br>

#### 부모 댓글 있을 때 Request

```json
"method": "POST"
"uri": "/api/v1/board/{id}/posts{id}/comments"
"body": {
    "userId" : 1,
    "postId" : 1,
    "parentId" : 1,
    "isPostAnonymous" : true,
    "isCommentAnonymous" : true,
    "content" : "test1"
}

```

</br>

#### 부모 댓글 있을 때 Response

```json
HTTP/1.1 201
Location: /api/board/{id}/posts/{id}
Content-Type: application/json

{
  "message" : "댓글 생성 성공",
  "data": {
    "parentId": 1,
    "commentId": 2,
    "seq": 2,
    "content": "test1"
  }
}
```

</br>

#### 부모 댓글 없을 때 그리고 익명 아닐때 Request

```json
"method": "POST"
"uri": "/api/v1/board/{id}/posts/{id}/comments"
"body" : {
    "userId" : 1,
    "postId" : 1,
    "parentId" : null,
    "isPostAnonymous" : true,
    "isCommentAnonymous" : false,
    "content" : "test1"
}

```

</br>

#### 부모 댓글 없을때 그리고 익명 아닐때 Response

```json
HTTP/1.1 201
Location: /api/board/{id}/posts/{id}
Content-Type: application/json

{
  "message" : "댓글 생성 성공",
  "data": {
    "parentId": null,
    "commentId": 1,
    "seq": null,
    "content": "test1"
  }
}
```

</br>

## 02. 댓글 조회

</br>

### 댓글 조회 Request

```json

```

### 댓글 조회 Response

```json
fetch join으로 Post랑 Post 정보 다 불러와야할 것같은데...
Post쪽 다시 보고 수정하겠습니다..
```

## 03. 댓글 삭제

</br>

### 댓글 삭제 Request

```json
"method": "PUT"
"uri": "/api/v1/board/{id}/posts/{id}/comments"
"body": {
  "commentId" : 1
}
```

### 댓글 삭제 Response

```json
HTTP/1.1 200
"message" : "댓글 삭제 성공",
  "data": {

  }
```

## 04. 댓글 좋아요 생성

</br>

### 댓글 좋아요 생성 Request

```json
"method": "POST"
"uri": "/api/v1/board/{id}/posts/{id}/comments"
"body": {
  "commentId" : 1
}
```

### 댓글 좋아요 생성 Resposne

```json
HTTP/1.1 201
"message" : "댓글 좋아요 생성 성공",
  "data": {

  }
```

## 05. 댓글 좋아요 삭제

</br>

### 댓글 좋아요 삭제 Request

```json
"method": "DELETE"
"uri": "/api/v1/board/{id}/posts/{id}/comments"
"body": {
  "commentId" : 1
}
```

### 댓글 좋아요 삭제 Resposne

```json
HTTP/1.1 200
"message" : "좋아요 삭제 성공",
  "data": {
    
  }
```