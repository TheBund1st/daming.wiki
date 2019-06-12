`Daming`提供了三种集成模式

### 模式一: 嵌入模式，进程内集成
#### 适用场景
1. 单体遗留系统，短期内没有微服务拆分计划
#### 如何使用
1. `User Agent`使用`Daming`提供的发送验证码API，向给定手机号码发送验证码
2. `User Agent`在需要短信验证保护的API提交中附带提交验证码，服务端在使用`Daming`提供的`SmsVerificationCommandHandler.handle(VerifySmsVerificationCodeCommand)`完成验证  

![](https://github.com/TheBund1st/daming-docs/blob/master/monolithic-sequence.png)
#### 其他
请关闭默认的[JWT机制](https://github.com/TheBund1st/daming/wiki/Disable-Issuing-Jwt-in-your-monolithic-application)

### 模式二: API集成
#### 适用场景
1. 单体应用起步，有微服务拆分计划
2. 微服务起步，没有BFF(Backend for Frontend)
#### 如何使用
1. `User Agent`使用`Daming`提供的发送验证码API，向给定手机号码发送验证码
2. `User Agent`使用`Daming`提供的验证验证码API，验证`User Agent`提交的手机号码和验证码正确，并将验证通过的手机号码签发为一个短时超时的`JWT`
3. `User Agent`在需要短信验证保护的API提交中附带提交`JWT`，服务端在使用`Daming SDK`提供的`SmsVerificationJwtVerifier`及其他声明式机制验证`JWT`签发自`Daming`、手机号码已验证  

![](https://github.com/TheBund1st/daming-docs/blob/master/api-sequence.png)
#### 其他
[JWT签发机制](https://github.com/TheBund1st/daming/wiki/Signing-your-Sms-Verification-JWT)  
[JWT验证机制](https://github.com/TheBund1st/daming/wiki/Verifying--Sms-Verification-JWT)

### 模式三: BFF集成
#### 适用场景
1. 微服务起步，有前置BFF
#### 如何使用
1. `User Agent`向`BFF`请求发送验证码，`BFF`将请求转到`Daming`提供的发送验证码API，向给定手机号码发送验证码
2. `User Agent`在需要短信验证保护的API提交中附带提交验证码  
  2.1 `BFF`使用`Daming`提供的验证验证码API，验证`User Agent`提交的手机号码和验证码正确，并将验证通过的手机号码签发为一个短时超时的`JWT`  
  2.2 `BFF`在需要短信验证保护的API提交中附带提交`JWT`，该API的服务端在使用`Daming SDK`提供的`SmsVerificationJwtVerifier`及其他声明式机制验证`JWT`签发自`Daming`、手机号码已验证  

![](https://github.com/TheBund1st/daming-docs/blob/master/bff-sequence.png)
#### 其他
[JWT签发机制](https://github.com/TheBund1st/daming/wiki/Signing-your-Sms-Verification-JWT)  
[JWT验证机制](https://github.com/TheBund1st/daming/wiki/Verifying--Sms-Verification-JWT)


