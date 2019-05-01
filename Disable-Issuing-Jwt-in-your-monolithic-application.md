`Daming`提供了内建的验证短信验证码的API端点，当验证成功后会签发`JWT`给下游的API说明该手机号码已被验证通过。  
但如果你在单体应用内，可能希望直接使用Java API将验证嵌入到自己的API中，以便减少`User Agent`调用API的次数。  
`Daming`提供了`daming.jwt.enabled`配置项方便你可以关闭内建JWT的组件和验证API了。

你可以通过环境变量\配置文件设置该配置项：
```
# application-{profile}.properties
daming.jwt.enabled=false
```

