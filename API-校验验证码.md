验证给定手机号码，收到了[Sms Verification Scope](https://github.com/TheBund1st/daming/wiki/Sms-Verification-Scope-Validation)的验证码。

#### Request
```
DELETE /api/sms/verification/code
```
该地址可通过`daming.http.endpoints.verifySmsVerificationCodePath`配置

| name | type| required | description | validation
|---|---|---|---|---|
| mobile | String | true | 手机号码 | [可定制规则](https://github.com/TheBund1st/daming/wiki/%E8%87%AA%E5%AE%9A%E4%B9%89%E6%89%8B%E6%9C%BA%E5%8F%B7%E7%A0%81%E6%A0%A1%E9%AA%8C%E8%A7%84%E5%88%99) |
| scope  | String | true | [Sms Verification Scope](https://github.com/TheBund1st/daming/wiki/Sms-Verification-Scope-Validation) | [可定制规则](https://github.com/TheBund1st/daming/wiki/Sms-Verification-Scope-Validation#svs%E6%A0%A1%E9%AA%8C%E6%9C%BA%E5%88%B6) |
| code  | String | true | [Sms Verification Scope](https://github.com/TheBund1st/daming/wiki/Sms-Verification-Scope-Validation) | [可定制规则](https://github.com/TheBund1st/daming/wiki/Sms-Verification-Scope-Validation#svs%E6%A0%A1%E9%AA%8C%E6%9C%BA%E5%88%B6) |


Example:  
```
curl -v -H 'Content-Type:application/json;charset=UTF-8' -XDELETE localhost:8080/api/sms/verification/code -d '{"mobile": "your-mobile-phone-number", "scope": "DEMO", "code": "123456" }'
```

#### Response
status code: 200 (OK)

Example:  
```
{"token":"eyJhbGciOiJSUzI1NiJ9.eyJzdWIiOiJ2ZXJpZmllZE1vYmlsZVBob25lTnVtYmVyIiwibW9iaWxlIjoiMTM5MTc3Nzc3NjMiLCJzY29wZSI6IkRFTU8iLCJleHAiOjE1NjAyNjgzNjV9.hAmB725zVor3mu0lCNlyIjdvnmaRhFmoVRdJUUUMHEEXFo2lBRTlV_1Te02Br0_Juz8gnpAW-8rtVptaFV3fIYogd-T4pVQw4ahXnWV7u_pOkLZLdvOg38v2WRL6YOYDAF1EoFqJU5unnG6bgCFY3dfQFOuggExyPoUUV6ZLh7pvNuDz-fhGzjH9fVrpC9zuxjUU_EHxXxqGg-FTyB9cprqorNdYUvoHJcWSeGUjvVhiSMdn_QqetYFECPyWsFaL7uDtNbBP3ePD-17jcJg_QG1S9mwtnOaD4tNgR0muKbzxoNP7Wzn6BpuQ0dKk-aLzJ5sIMcJ_ZFa5ysB1mDTCRA"}
```
如果使用JWT验证工具解析该token（如果没有现成的工具，可使用https://jwt.io/），应该会得到
```
{
  "sub": "verifiedMobilePhoneNumber",
  "mobile": "your-mobile-phone-number",
  "scope": "DEMO",
  "exp": 1560268365
}
```
它表示Daming已验证该mobile对于scope有效，该token在exp前有效。
