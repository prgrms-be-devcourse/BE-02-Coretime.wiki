---
Title: 댓글 API
Author: Jung
CreatedDate: 2022.06.26
---

## Table of Contents

- [Table of Contents](#table-of-contents)
- [01. 댓글 생성](#01-댓글-생성)
  - [익명 게시글일 때](#익명-게시글일-때)
    - [부모 댓글 없을 때 Request](#부모-댓글-없을-때-request)
    - [부모 댓글 없을때 Response](#부모-댓글-없을때-response)
    - [부모 댓글 있을 때 Request](#부모-댓글-있을-때-request)
    - [부모 댓글 있을 때 Reqset](#부모-댓글-있을-때-reqset)
  - [익명 게시글 아닐때](#익명-게시글-아닐때)
    - [댓글 생성 Request - 부모 댓글 있을 때](#댓글-생성-request---부모-댓글-있을-때)
    - [댓글 생성 Response - 부모 댓글 있을 때](#댓글-생성-response---부모-댓글-있을-때)
    - [익명 게시글 아닐 때](#익명-게시글-아닐-때)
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
"uri": "/api/v1/comments"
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
Location: http://localhost:8080
Content-Type: application/json

{
  "id": 2,
  "content": "test1"
}
```

</br>

#### 부모 댓글 있을 때 Request

```json
"method": "POST"
"uri": "/api/v1/comments"
"body" : {
    "userId" : 1,
    "postId" : 1,
    "parentId" : 1,
    "isPostAnonymous" : true,
    "isCommentAnonymous" : true,
    "content" : "test1"
}

```

</br>

#### 부모 댓글 있을 때 Reqset

```json
HTTP/1.1 201
Location: http://localhost:8080
Content-Type: application/json

{
  "id": 2,
  "content": "test1"
}
```

</br>

### 익명 게시글 아닐때

#### 댓글 생성 Request - 부모 댓글 없을 때

#### 댓글 생성 Response - 부모 댓글 없을 때


## 02. 댓글 조회

</br>

### 댓글 조회 Request

```json

```

### 댓글 조회 Response

```json

```

## 03. 댓글 삭제

</br>

### 댓글 삭제 Request

```json

```

### 댓글 삭제 Response

```json

```

## 04. 댓글 좋아요 생성

</br>

### 댓글 좋아요 생성 Request

```json

```

### 댓글 좋아요 생성 Resposne

```json

```

## 05. 댓글 좋아요 삭제

</br>

### 댓글 좋아요 삭제 Request

```json

```

### 댓글 좋아요 삭제 Resposne

```json

```
