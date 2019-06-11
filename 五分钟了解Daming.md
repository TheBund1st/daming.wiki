我们将协助您在5分钟内使用`Daming`搭建一个短信验证的示例。

#### 前置准备
1. 一个空白的[Spring Boot 2](https://spring.io/projects/spring-boot)项目，您可以使用[Initializer](https://start.spring.io/)快速搭建一个
2. 依赖管理工具，假设您使用的是[gradle](https://gradle.org/)
3. 一个本地的[Redis](https://redis.io/)实例
4. 你最喜欢的`IDE`，例如[IntelliJ IDEA](https://www.jetbrains.com/idea/)

#### 安装Daming
您可以从`Maven Central`获得`Daming`的最新版本：[![Maven Central](https://maven-badges.herokuapp.com/maven-central/com.github.hippoom/sms-verification-starter/badge.svg)](https://maven-badges.herokuapp.com/maven-central/com.github.hippoom/sms-verification-starter)，使用`gradle`安装`Daming`：
```groovy
compile "com.github.hippoom:sms-verification-starter:${latestVersion}"

# 使用 spring-data-redis 2.x 
compile "org.springframework.data:spring-data-redis:2.1.2.RELEASE"
```


#### 请求发送验证码

#### 校验验证码

#### 进一步阅读

Here is how to use daming components to implement the feature:
![](http://hippoom.github.io/images/daming/flow-send-sms-verification-code.png)
![](http://hippoom.github.io/images/daming/flow-verify-sms-verification-code.png)


Add this starter to your project

With gradle:
```groovy
compile group: "com.github.hippoom:sms-verification-starter:${latestVersion}"

# RedisSmsVerificationStore depends on this
compile "org.springframework.data:spring-data-redis:2.1.2.RELEASE"
```

You'll need to setup private key location so that the application can generate a JWT once the mobile number is verified.

```properties
# application-{profile}.properties
daming.jwt.privateKeyFileLocation=/home/your-app/sms-verification-private.der
```
Start your app, and run

```jshelllanguage
>curl -H 'Content-Type: application/json' -XPOST ${host}:${port}/api/sms/verification/code -d '{"mobile": "${your mobile}"}'
```

You'll see the following log entry
```jshelllanguage
Sending verification code ${a code} to mobile {your masked mobile}, the code is expiring in PT1M
```

Copy the code and run this since it does not send you a message by default 

```jshelllanguage
>curl -H 'Content-Type: application/json' -XDELETE ${host}:${port}/api/sms/verification/code -d '{"mobile": "${your mobile}","code":"${the code}"}'
{"token":"{a very long string}"}%
```

## What I can do with the JWT
The JWT contains the mobile phone number that has been verified. The client can sent it to next endpoint such as register or login.
The endpoint should verify the JWT with the public key paired to the private key and extract the mobile:

```java
Jwts.parser().setSigningKey(getPublicKey("./sms-verification-public.der"))
                .parseClaimsJws(actual).getBody().get("mobile")
                
private PublicKey getPublicKey(String filename) throws Exception {

        byte[] keyBytes = Files.readAllBytes(Paths.get(filename))

        X509EncodedKeySpec spec =
                new X509EncodedKeySpec(keyBytes)
        KeyFactory kf = KeyFactory.getInstance("RSA")
        return kf.generatePublic(spec)
    }                
```

 

## Using Aliyun Sms

The starter supports aliyun sms out of box, you can enable it by 

```properties
# application-{profile}.properties
daming.sms.provider=aliyun
```

And access key and secret if you don't have a configured IAcsClient instance

```properties
daming.aliyun.accessKeyId={your key id}
daming.aliyun.accessKeySecret={your key secret}
```

Do remember to include aliyun sdk in your dependencies

```groovy
    compile("com.aliyun:aliyun-java-sdk-core:4.0.6")
    compile("com.aliyun:aliyun-java-sdk-dysmsapi:1.1.0")
```

or with a configured IAcsClient instance named `acsClient`


```java
@Bean(name="acsClient")
public IAcsClient acsClient() {
    IClientProfile profile = DefaultProfile.getProfile(regionId, accessKeyId, accessKeySecret);
    DefaultProfile.addEndpoint("cn-hangzhou", "cn-hangzhou", "Dysmsapi", "dysmsapi.aliyuncs.com");
    // other configurations
    return new DefaultAcsClient(profile);
}

```

The last step is to configure sms signature and template code, you can find them on Aliyun Sms's console

```properties
daming.aliyun.sms.signature={your text} #encode it in unicode
daming.aliyun.sms.templateCode={your code}
```