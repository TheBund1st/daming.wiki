### JWT验证机制
`Daming`提供了默认的`JWT`验证机制。你可以将`SmsVerificationRequired`注解到需要保护的API Handler Method：
```
@RestController
public class VeryImportantOperationController {

    //该注解将验证默认名为X-SMS-VERIFICATION-JWT的HTTP HEADER所带的JWT
    @SmsVerificationRequired(scope = "VIO")
    @PostMapping(path = "/very/important/operation")
    public Object theOperationRequiresSmsVerification(SmsVerificationClaims smsVerificationClaims) {
        return smsVerificationClaims;
    }
}
```

#### JWT公钥加载实现
`Daming`提供了`JwtKeyLoader`作为密钥加载的抽象，并且提供了`JwtPublicKeyLoader`读取`RSA`公钥。  
你可以通过提供`JwtKeyLoader`的自定义实现并在`Spring Application Context`中将其注册为`smsVerificationJwtParsingKeyLoader`来替换该默认实现，
```
@Component("smsVerificationJwtParsingKeyLoader")
public class MyJwtKeyLoader implements JwtKeyLoader {
    // omitted codes
}
```

#### 密钥内容加载实现
`Daming`提供了`KeyBytesLoader`作为密钥内容加载的抽象，并且提供了`FileKeyLoader`读取本地文件中的密钥内容。你可以通过环境变量\配置文件设置本地密钥文件的地址：

```
# application-{profile}.properties
daming.sdk.jwt.key.file.location=/home/your-app/a-private-key.der
```

 