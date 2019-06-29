`SmsVerificationCodeSenderInterceptor`是`0.9.6`引入的扩展`SmsVerificationCodeSender`的机制。
可以实现阻止验证码短信发送，也可以实现在发送成功后接上自定义的行为。

默认的[短信发送白名单](https://github.com/TheBund1st/daming/wiki/Sms-Whitelist)即通过该机制实现。