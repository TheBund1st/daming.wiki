To request for a sms PIN for [Sms Verification Scope](https://github.com/TheBund1st/daming/wiki/Sms-Verification-Scope-Validation), you can use this API.

#### Request
```
POST /api/sms/verification/code
```
You can change the default url by setting `daming.http.endpoints.sendSmsVerificationCodePath`

| name | type| required | description                                                                                           | validation                                                                                                                                                     
|---|---|---|-------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| mobile | String | true | your mobile phone number                                                                              | [customization](https://github.com/TheBund1st/daming/wiki/%E8%87%AA%E5%AE%9A%E4%B9%89%E6%89%8B%E6%9C%BA%E5%8F%B7%E7%A0%81%E6%A0%A1%E9%AA%8C%E8%A7%84%E5%88%99) |
| scope  | String | true | [Sms Verification Scope](https://github.com/TheBund1st/daming/wiki/Sms-Verification-Scope-Validation) | [customization](https://github.com/TheBund1st/daming/wiki/Sms-Verification-Scope-Validation#svs%E6%A0%A1%E9%AA%8C%E6%9C%BA%E5%88%B6)                                   |

Example:  
```
curl -v -H 'Content-Type:application/json;charset=UTF-8' -XPOST localhost:8080/api/sms/verification/code -d '{"mobile": "your-mobile-phone-number", "scope": "DEMO"}'
```

#### Response
status code: 202 (Accepted)