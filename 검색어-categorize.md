# 검색어 categorize
```bash
GET /recommend/categorize-word?keyword=
```

## Request
* Headers
```json
{
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VySWR4Ijo0OSwiaWF0IjoxNjI3NDU1MTY5LCJleHAiOjE2NTg5OTExNjksInN1YiI6InVzZXJJbmZvIn0.7-emcIqkU4Z2lB9umn7X1Rz925NNEIEIsPjJn0w4IMk"
}
```

## Response
### 성공
```json
{
    "status": "success",
    "body": {
        "ctg": "7,22,25"
    }
}
```

### 실패
* token
```json
{
    "success": false,
    "code": 5001,
    "message": "토큰을 입력해 주세요."
}
```
```json
{
    "success": false,
    "code": 5002,
    "message": "토큰 유효기간이 만료되었습니다."
}
```
```json
{
    "success": false,
    "code": 5003,
    "message": "유효하지 않은 토큰입니다."
}
```