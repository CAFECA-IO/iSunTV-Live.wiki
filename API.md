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

## sendEmail
寄送 Email 信件回覆 - iSunTV 信件回覆功能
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
