

## 메인 뷰   

### [GET] 전체 친구 프로필 리스트 조회
URL : 54.180.159.90:5000/friends

1. 요청 헤더   
```
`Content-Type` : `application/json`
```
2. 성공 (Response-Body)   
```
{
    "success": true,
    "data": {
        "FriendsList": [
            {
                "name": "채정아",
	        "part" : "서버",
		"mbti" : "entp",
		"image" : "s3~EEWWE",
		"place" : "홍대 나와바리", 
		"face" : "너구리"	
		"answer1" : "쌓여있다",
		"answer2" : "낮코"
            },
            {
                "name": "채정아",
	        "part" : "서버",
		"mbti" : "entp",
		"image" : "s3~EEWWE",
		"place" : "홍대 나와바리", 
		"face" : "너구리"
		"answer1" : "쌓여있다",
		"answer2" : "낮코"
            }	
        ]
    }
}
```
3. 실패   
```
{
    "success": false,
    "message": "전체 프로필 조회 실패"
}
```
## 프로필 조회 뷰   

### [GET] 선택한 친구 프로필 조회   
URL : 54.180.159.90:5000/friends/:id   

1. 요청 헤더   
```
`Content-Type` : `application/json`
```    
2. 성공 (Response-Body)
```{
    "success": true,
    "data": {
		    "name": "채정아",
	            "part" : "서버",
		    "mbti" : "entp",
		    "image" : "s3~EEWWE",
		    "place" : "홍대 나와바리", 
		    "face" : "너구리"
		    "answer1" : "쌓여있다",
		    "answer2" : "낮코",
                    "tmi" : "ㅇㅇㅇ"
    }
}   
```
3. 실패   
```
{
    "success": false,
    "message": "친구 프로필 조회 실패"
}  
```
## 친구 추가 뷰   

### [POST] 
URL : 54.180.159.90:5000/friends   

1. 요청 헤더   
```
`Content-Type` : `application/json`
```   

2. 요청 바디 (Request-Body)   
```
{
	"name" : "채정아",
	"part" : "서버", 
	"mbti" : "entp",
	"image" : "s3~",
	"place" : "홍대",
	"face" : "너구리",
	"banmo" : true,
	"answer1" : "쌓여있다",
	"answer2" : "낮코",
        "tmi" : null
}   
``` 
4. 성공 (Response-Body)   
```
{
	"status" :200,
	"success": true,
	"messsage" : "프로필 저장 성공"
}
```
3. 실패   
```
{
    "success": false,
    "message": "프로필 저장 실패했습니다."
}
```