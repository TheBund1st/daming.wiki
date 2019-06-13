为给定手机号码，申请[Sms Verification Scope](https://github.com/TheBund1st/daming/wiki/Sms-Verification-Scope-Validation)的验证码。

#### Request
```
POST /api/sms/verification/code
```
该地址可通过`daming.http.endpoints.sendSmsVerificationCodePath`配置

| name | type| required | description | validation
|---|---|---|---|---|
| mobile | String | true | 手机号码 |  |
| scope  | String | true | [Sms Verification Scope](https://github.com/TheBund1st/daming/wiki/Sms-Verification-Scope-Validation) |  |

Example:  
```
curl -v -H 'Content-Type:application/json;charset=UTF-8' -XPOST localhost:8080/api/sms/verification/code -d '{"mobile": "your-mobile-phone-number", "scope": "DEMO"}'
```

#### Response
status code: 202 (Accepted)