# 这个是markdown格式的
```java
    @Configuration
    @EnableResourceServer
    @EnableGlobalMethodSecurity(prePostEnabled = true)
    public class ResourceServerConfig extends ResourceServerConfigurerAdapter {
    
      @Autowired
      private RedisConnectionFactory redisConnectionFactory;
    
      @Bean
      public TokenStore redisTokenStore (){
        return new RedisTokenStore(redisConnectionFactory);
      }
    
      @Override
      public void configure(ResourceServerSecurityConfigurer resources) {
    
      }
    }
```

