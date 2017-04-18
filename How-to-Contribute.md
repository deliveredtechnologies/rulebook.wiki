```java    
    RuleBookBuilder ruleBook = RuleBookBuilder.create()
      .addRule(rule -> rule
        .when(f -> true) //not required; shown for illustrative purposes
        .then(f -> f.setValue("msg", "RuleBook is the best!")))
      .addRule(rule -> rule
        .using("msg")
        .then(System.out::println))
      .build();
```