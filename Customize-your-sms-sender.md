The `SmsVerificationSender` is a port (Ports and Adapter Term) that is responsible for sending the code to the given mobile phone number. You can develop your own adapters to support a customized sending implementation (new sms providers or new sending policies)

![](http://hippoom.github.io/images/daming/extending-sms-verification-sender.png)


If you want to add features before or after sending the PIN, you can consider extend `SmsVerificationCodeSenderInterceptor`, please refer to [this](https://github.com/TheBund1st/daming/wiki/Extend-SmsVerificationCodeSenderInterceptor) for more information 
