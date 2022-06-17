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
GET /api/v1/timetables?year={year}&semester={semester}
```
```year```: 연도   
```semester```: 학기(FIRST, SECOND, SUMMER, WINNER)

### RESPONSE
```
SUCCESS 200
{
  "message": "시간표 목록 조회 완료",
  "data": {
      "timetables": [
        {
            "timeTableId": "11",
            "name": "시간표1",
            "year": 2022,
            "semester": "SECOND"
        },
        ...
      ]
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
