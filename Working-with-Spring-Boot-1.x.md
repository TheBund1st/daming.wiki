如果你的项目正在使用`spring-boot``1.x`，并且受制于各种因素而暂时无法升级。
这时，如果直接引入`sms-verification-starter`，在运行时会出现`spring-data-redis`版本兼容的各种错误，详见[这里](https://github.com/TheBund1st/daming/issues/18)。

`Daming`为此做了一些兼容的努力，内建的各个`RedisAdapter`会使用`DeleteFromRedis`来执行删除操作，以便将其和某个特定版本的`RedisTemplate`解耦。使用`spring-data-redis``1.x`(由 `spring-boot``1.x`引入)的项目可以在项目中像这样扩展该接口:

```
@RequiredArgsConstructor
@Component
public class DeleteFromRedisUsingSpringDataRedis1 implements DeleteFromRedis {
    //1.x RedisTemplate 
    private final StringRedisTemplate stringRedisTemplate;

    @Override
    public void delete(String key) {
        stringRedisTemplate.delete(key);
    }
}
```
`Daming`会自动为各内建`RedisAdapter`注入该`Bean`。

最后，你可以参考[spring-data-redis-1.x-adatper](https://github.com/TheBund1st/daming/tree/master/spring-data-redis-1.x-adatper)