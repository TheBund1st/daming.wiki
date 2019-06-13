我们将协助您在15分钟内使用`Daming`搭建一个短信验证的微服务。

#### 前置准备
1. 一个空白的[Spring Boot 2](https://spring.io/projects/spring-boot)项目，您可以使用[Initializer](https://start.spring.io/)快速搭建一个
2. 依赖管理工具，假设您使用的是[gradle](https://gradle.org/)
3. 一个本地的[Redis](https://redis.io/)实例
4. 签发[JWT](https://jwt.io/)所需的私钥，可以[自行制作](https://www.digicert.com/ssl-support/openssl-quick-reference-guide.htm)，也可以拷贝本项目源码中的[私钥](https://github.com/TheBund1st/daming/blob/master/sms-verification-core/sms-verification-private.der)（仅用作演示，请勿使用在生产用途）
5. 你最喜欢的`IDE`，例如[IntelliJ IDEA](https://www.jetbrains.com/idea/)

#### 安装并配置Daming
1. 安装  
您可以从`Maven Central`获得`Daming`的最新版本：[![Maven Central](https://maven-badges.herokuapp.com/maven-central/com.github.hippoom/sms-verification-starter/badge.svg)](https://maven-badges.herokuapp.com/maven-central/com.github.hippoom/sms-verification-starter)，使用`gradle`安装`Daming`：
```groovy
compile "com.github.hippoom:sms-verification-starter:${latestVersion}"

# 使用 spring-data-redis 2.x 
compile "org.springframework.data:spring-data-redis:2.1.2.RELEASE"
```

2. 配置  
由于还需要一些简单的配置，指导`Daming`如何工作，在`spring-boot`项目中，可以使用[profile或环境变量](https://docs.spring.io/spring-boot/docs/current/reference/html/boot-features-external-config.html)来注入配置项：  

```properties
# src/main/resources/application.properties

# 设置验证码用途
daming.sms.verification.scope.valid=DEMO

# 设置校验成功后签发JWT时使用的私钥
daming.jwt.key.file=/home/your-app/sms-verification-private.der 
```

3. 启动应用
`Daming`已经准备就绪，启动您的`spring-boot`应用！

#### 请求发送验证码
打开终端，使用`Daming`内置的API请求验证码：
```jshelllanguage
curl -v -H 'Content-Type:application/json;charset=UTF-8' -XPOST localhost:8080/api/sms/verification/code -d '{"mobile": "your-mobile-phone-number", "scope": "DEMO"}'
```
默认情况下，`Daming`并不会真的发送短信，而是在日志中输出：
```
c.t.d.sms.SmsVerificationCodeSenderStub  : Sending [DEMO] code 262843 to [your-mobile-phone-number], the code is expiring in PT1M
```
取其中`code`后的6位数字待用。

#### 校验验证码
打开终端，使用`Daming`内置的API校验验证码：
```jshelllanguage
curl -v -H 'Content-Type:application/json;charset=UTF-8' -XDELETE localhost:8080/api/sms/verification/code -d '{"mobile": "your-mobile-phone-number", "scope": "DEMO", "code": "the code"}'
```
应该会得到如下响应:
```jshelllanguage
{"token":"eyJhbGciOiJSUzI1NiJ9.eyJzdWIiOiJ2ZXJpZmllZE1vYmlsZVBob25lTnVtYmVyIiwibW9iaWxlIjoiMTM5MTc3Nzc3NjMiLCJzY29wZSI6IkRFTU8iLCJleHAiOjE1NjAyNjgzNjV9.hAmB725zVor3mu0lCNlyIjdvnmaRhFmoVRdJUUUMHEEXFo2lBRTlV_1Te02Br0_Juz8gnpAW-8rtVptaFV3fIYogd-T4pVQw4ahXnWV7u_pOkLZLdvOg38v2WRL6YOYDAF1EoFqJU5unnG6bgCFY3dfQFOuggExyPoUUV6ZLh7pvNuDz-fhGzjH9fVrpC9zuxjUU_EHxXxqGg-FTyB9cprqorNdYUvoHJcWSeGUjvVhiSMdn_QqetYFECPyWsFaL7uDtNbBP3ePD-17jcJg_QG1S9mwtnOaD4tNgR0muKbzxoNP7Wzn6BpuQ0dKk-aLzJ5sIMcJ_ZFa5ysB1mDTCRA"}
```
如果使用JWT验证工具解析该`token`（如果没有现成的工具，可使用https://jwt.io/），应该会得到
```
{
  "sub": "verifiedMobilePhoneNumber",
  "mobile": "your-mobile-phone-number",
  "scope": "DEMO",
  "exp": 1560268365
}
```
它表示`Daming`已验证该`mobile`对于`scope`有效，该token在`exp`前有效。

#### 进一步阅读
如您所见，仅仅简单的几行配置，就可以启动一个短信验证服务。
另一方面，如果您有以下疑惑：  
1. 请求验证码时要求的scope是用来做什么的？请参考[这里](https://github.com/TheBund1st/daming/wiki/Sms-Verification-Scope-Validation)
2. 为什么要签发JWT？请参考[这里](https://github.com/TheBund1st/daming/wiki/Signing-your-Sms-Verification-JWT)  
3. 如何集成短信供应商？请参考[这里](https://github.com/TheBund1st/daming/wiki/Customize-your-sms-sender)  
4. 我能为单体应用嵌入Daming吗？请参考[这里](https://github.com/TheBund1st/daming/wiki/%E9%9B%86%E6%88%90%E6%A8%A1%E5%BC%8F)

