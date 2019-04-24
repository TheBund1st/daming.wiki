### 验证码破解保护机制
`Daming`提供了开箱即用的验证码破解保护机制。对给定的`mobile`和`scope`，使用错误的验证码尝试验证次数过多，`Daming`会自动使该`mobile`和`scope`的验证码时效，以避免该验证码被暴力破解。

可以使用配置文件/环境变量修改默认阈值（默认为5次）
```
# application-{profile}.properties
daming.sms.verification.code.max-failures=3
```



 