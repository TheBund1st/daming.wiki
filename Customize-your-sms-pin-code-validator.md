To protect `daming` from invalid User Agent，`com.thebund1st.daming.core.SmsVerificationCodePattern` provides an abstraction for validating SMS PIN.

#### By default implementation
By default, `daming` provides a by default implementation of 6 digits for `SmsVerificationCodePattern`

#### You can customize it by
Wiring any `SmsVerificationCodePattern` implementation into `Spring ApplicationContext`
```
@Component
public class MySmsVerificationCodePattern implements SmsVerificationCodePattern {

    @Override
    public boolean matches(SmsVerificationCode value) {...}
}
```


 