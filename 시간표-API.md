## 시간표 생성
### REQUEST
* request url
```
POST /api/v1/timetables
```

* request body
```
{
  "name": "시간표1",
  "semester": "SECOND",
  "year": 2022,
}
```
```semester```: 학기(FIRST, SECOND, SUMMER, WINNER)

### RESPONSE
```
SUCCESS 201
{
  "message": "시간표 생성 완료"
}
```

## 시간표 목록 조회
### REQUEST
* request url
```
GET /api/v1/timetables?year={year}&semester={semester}&page={page}&size={size}
```
```year```: 연도
```semester```: 학기(FIRST, SECOND, SUMMER, WINNER)

### RESPONSE
```
SUCCESS 200
{
  "message": "테이블 목록 조회 완료",
  "data": {
      "content": [
        {
            "timeTableId": "11",
            "name": "시간표1",
            "semester": "SECOND",
            "year": 2022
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


## 시간표 조회
### REQUEST
### RESPONSE

## 시간표 수정 ...

## 시간표 삭제
### REQUEST
### RESPONSE
