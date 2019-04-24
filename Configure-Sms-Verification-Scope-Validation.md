### 什么是Sms Verification Scope (以下简称SVS)
在应用中，可能存在多个功能需要短信验证保护。安全起见，希望验证码专码专用。如，尽管是同一个手机号，短信登录的验证码，和修改密码的验证码，应当独立分开使用。  
`Daming`提供了`SVS`机制，在`请求短信验证码`和`验证短信验证码`时，需要指定`Scope`，见API文档（TODO）

### SVS校验机制
为避免User Agent传入非法的`SVS`，`com.thebund1st.daming.core.SmsVerificationScopePattern`为`SVS`的校验实现提供了抽象，你可以在项目中扩展该接口来定制校验机制。

#### 默认的校验实现
`Daming`为`SmsVerificationScopePattern`提供了开箱即用的实现`StaticSmsVerificationScopePattern`，并可以通过配置文件/环境变量设置合法的`SVS`：
```
# application-{profile}.properties
# 可使用','分隔多个SVS
daming.sms.verification.scope.valid=SMS_LOGIN, VERY_IMPORTANT_OPERATION, ANOTHER
```
#### 自定义的校验实现
任何注册到`Spring ApplicationContext`的`SmsVerificationScopePattern`都可以替换`Daming`的默认实现：
```
@Component
public class MySmsVerificationScopePattern implements SmsVerificationScopePattern {

    @Override
    public boolean matches(SmsVerificationScope value) {...}
}
```


 