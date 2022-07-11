path method header body response

## 統一的Response格式
```json
{
  "powerby": "iSunTV API v1.0.0",
  "success": true,
  "code": "00000000",
  "message": "Human-readable medium",
  "payload": {}
}
```

## getProgramlist
查看所有節目表資料

### HTTP Request
```
GET /api/v1/chinasun/programlist
```

### Request
#### Request Example
查看所有節目資料
```
GET /api/v1/chinasun/programlist
```

### Response
#### Response Example
```json
{
  "powerby": "iSunTV API v1.0.0",
  "success": true,
  "code": "00000000",
  "message": "sent ok",
  "payload": [{"prgID":null,"prgName":"解碼區塊鏈","PlayTime":"2022-05-22T16:01:00.000Z","prgColumn":"訪談"},{"prgID":null,"prgName":"區塊鏈風雲人物-吳思進","PlayTime":"2022-05-22T16:31:00.000Z","prgColumn":"訪談"},{"prgID":null,"prgName":"鄉土中國-大山裡的女豬倌","PlayTime":"2022-05-22T16:45:00.000Z","prgColumn":"紀錄片"},{"prgID":null,"prgName":"往事歲月-苦痛的過往","PlayTime":"2022-05-22T17:10:00.000Z","prgColumn":"人物傳記"},{"prgID":null,"prgName":"遊在中國-心中的香巴拉(下)","PlayTime":"2022-05-22T17:36:00.000Z","prgColumn":"旅遊"}...]
}
```

## sendEmail
寄送 Email 信件 - iSunTV 用戶回饋
```
POST /api/v1/sendmail 
```

### Request
#### Request Example
寄送 iSunTV 用戶回饋信件
```
POST /api/v1/sendmail
```

#### Request Parameters
```json
{
    "comment": "user's comment",
}
```

### Response
#### Response Example
```json
{
  "powerby": "iSunTV API v1.0.0",
  "success": true,
  "code": "00000000",
  "message": "sent ok",
  "payload": {}
}
```
