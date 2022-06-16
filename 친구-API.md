## 친구 요청 보내기
### REQUEST

* request url
```
POST /api/v1/friends/requests
```

* request body
```
{
   "followerId": “1”,
   "followeeId": “2”
}
```
 ```followerId```: 친구 요청을 하는 사용자의 ID  
 ```followeeId```: 친구 요청을 받는 사용자의 ID  

### RESPONSE
* 성공
```
SUCCESS 201
{
  "message": "친구 요청 완료"
}
```

* 실패  
ID가 존재하지 않는 경우 친구 요청을 수행할 수 없다.
```
{
  "errorCode": "",
  "message": "친구 요청 실패"
}
```

## 친구 요청 취소
### REQUEST
* request url
```
DELETE /api/v1/friends/requests
```

* request body
```
{
  "followerId": “1”,
  "followeeId": “2”	
}
```
  ```followerId```: 친구 요청을 하는 사용자의 ID  
  ```followeeId```: 친구 요청을 받는 사용자의 ID  

### RESPONSE
* 성공
```
SUCCESS 200
{
  "message": "친구 요청 취소 완료"
}
```
* 실패   
이미 친구 요청이 수락된 경우 친구 요청 취소를 할 수 없다.
```
{
  "errorCode": "",
  "message": "친구 요청 취소 실패"
}
```

## 친구 요청 수락
### REQUEST
* request url
```
POST /api/v1/friends/requests/accept
```

* request body
```
{
  "followerId": “2”,
  "followeeId": “1”	
}
```
  ```followerId```: 친구 요청을 수락하는 사용자의 ID   
  ```followeeId```: 친구 요청을 보낸 사용자의 ID   

### RESPONSE
* 성공
```
SUCCESS 201
{
  "message": "친구 요청 수락 완료"
}
```

* 실패   
친구 요청이 취소된 경우 이를 수락할 수 없다.   
```
{
  "errorCode": "",
  "message": "친구 요청 수락 실패"
}
```

## 친구 요청 거절
### REQUEST
* request url
```
DELETE /api/v1/friends/requests/refuse
```

* request body
```
{
  "followerId": "1",
  "followeeId": "2"
}
```
 ```followerId```: 친구 요청을 하는 사용자의 ID  
 ```followeeId```: 친구 요청을 받는 사용자의 ID  

### RESPONSE
* 성공
```
SUCCESS 200
{
  "message": "친구 요청 거절 완료"
}
```

* 실패   
친구 요청이 없는 경우나 이미 친구인 경우 발생한 경우 친구 요청을 거절할 수 없다.
```
{
  "errorCode": "",
  "message": "친구 요청 거절 실패"
}
```
## 친구 요청 목록
### REQUEST
* request uri
```
GET /api/v1/friends/requests?type={type}&page={page}&size={size}
```
```type```: 요청 보낸 목록의 경우 SEND, 요청 받은 목록의 경우 ACCEPT

* request body
```
{
  "userId": "1"
}
```

### RESPONSE
```
SUCCESS 200
{
  "message": "친구 목록 조회 성공",
  "data": {
      "content": [
        {
            "id": "2",
            "nickname": "jerry"
        },
        ...
      ],
      "pageable": {
        "sort": {
            "empty": true,
            "sorted": false,
            "unsorted": true
          },
          "offset": 0,
          "pageNumber": 0,
          "pageSize": 5,
          "paged": true,
          "unpaged": false
      },
      "totalPages": 20,
      "totalElements": 100,
      "last": false,
      "size": 5,
      "number": 0,
      "sort": {
          "empty": true,
          "sorted": false,
          "unsorted": true
      },
      "numberOfElements": 5,
      "first": false,
      "empty": false
  }
}
```


## 친구 목록 조회
### REQUEST
* request url
```
GET /api/v1/friends?page={page}&size={size}
```

* request body
```
{
  "userId": "2"
}
```

### RESPONSE
```
SUCCESS 200
{
  "message": "친구 요청 목록 조회 성공",
  "data": {
      "content": [
        {
            "id": "1",
            "nickname": "jerry"
        },
        ...
      ],
      "pageable": {
        "sort": {
            "empty": true,
            "sorted": false,
            "unsorted": true
          },
          "offset": 0,
          "pageNumber": 0,
          "pageSize": 5,
          "paged": true,
          "unpaged": false
      },
      "totalPages": 20,
      "totalElements": 100,
      "last": false,
      "size": 5,
      "number": 0,
      "sort": {
          "empty": true,
          "sorted": false,
          "unsorted": true
      },
      "numberOfElements": 5,
      "first": false,
      "empty": false
  }
}
```
날짜가 오래된순(오름차순)으로 정렬

## 친구 삭제
### REQUEST
* request url
```
DELETE /api/v1/friends
```
* request body
```
{
  "userId": "1",
  "friendId": "2"
}
```

### RESPONSE
```
SUCCESS 200
{
  "message": "친구 삭제 성공"  
}
```