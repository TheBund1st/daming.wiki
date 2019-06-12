#### 什么是Sms Verification JWT (以下简称JWT)
在验证通过后，Daming会签发一个短时间内即超时的Json Web Token，其含义为“Daming已验证给定的手机号码已通过短信验证，有效期为X秒”。需要短信验证保护的其他API（以下简称Protected），通过验证该JWT确为Daming颁发即可达成验证手机号码的目的。

#### 进一步阅读
* 如何签发JWT，请看[这里](https://github.com/TheBund1st/daming/wiki/Signing-your-Sms-Verification-JWT)
* 如何验证JWT，请看[这里](https://github.com/TheBund1st/daming/wiki/Verifying--Sms-Verification-JWT)
* 如何关闭JWT机制，请看[这里](https://github.com/TheBund1st/daming/wiki/Disable-Issuing-Jwt-in-your-monolithic-application)