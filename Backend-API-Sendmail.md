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
## sendEmail
寄送 Email 信件 - iSunTV 用戶回饋
```
POST http://localhost:3000/api/v1/sendmail 
```

### Request
#### Request Example
寄送 iSunTV 用戶回饋信件
```
POST http://localhost:3000/api/v1/sendmail
```
#### Request Headers
```
Content-Type: application/json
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