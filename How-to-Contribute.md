```java    
    @Configuration
    public class SpringConfig {
        ...

        @Bean
        public RuleBookFactoryBean springRuleBook() {
            return new RuleBookFactoryBean("com.example.myrulebook");
        }
    }
```