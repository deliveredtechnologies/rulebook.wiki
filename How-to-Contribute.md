```java    
    @Rule
    public class MessageRule {
        @Given("msg")
        String msg;

        @Then
        public void thenMsg() {
            System.out.println("A message for you: " + msg);
        }
    }
```