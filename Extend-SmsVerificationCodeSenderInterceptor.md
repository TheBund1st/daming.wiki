`SmsVerificationCodeSenderInterceptor` is a new abstraction introduced from `0.9.6`.
You can block SMS PIN sending with it, or you can add custom behavior before or after sending SMS PIN.

The by default implementation of [sending whitelist](https://github.com/TheBund1st/daming/wiki/Sms-Whitelist) is an extension of it.