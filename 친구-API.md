## 친구 요청 보내기
### REQUEST

* request url
```
POST /api/v1/friends/requests
```

* request body
```
{
   followerId: “1”,
   followeeId: “2”,	
}
```
  * ```followerId```: 친구 요청을 하는 사용자의 ID
  * ```followeeId```: 친구 요청을 받는 사용자의 ID

### RESPONSE
* 성공
```
{
  message: "친구 요청 완료"
}
```

* 실패  
ID가 존재하지 않는 경우 친구 요청을 수행할 수 없다.
```
{
  errorCode: "",
  message: "친구 요청 실패"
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
  followerId: “1”,
  followeeId: “2”,	
}
```
  * ```followerId```: 친구 요청을 하는 사용자의 ID
  * ```followeeId```: 친구 요청을 받는 사용자의 ID

### RESPONSE
* 성공
```
{
  message: "친구 요청 취소 완료"
}
```
* 실패   
이미 친구 요청이 수락된 경우 친구 요청 취소를 할 수 없다.
```
{
  errorCode: "",
  message: "친구 요청 취소 실패"
}
```

## 친구 요청 수락


## 친구 요청 거절

## 친구 요청 받은 목록

## 친구 요청 보낸 목록

## 친구 목록 조회

## 친구 삭제