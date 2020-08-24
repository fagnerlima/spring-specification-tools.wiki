Define a new group of conditions.

Params:

- **operator**: the operator used in the group (`SpecOperator` enum).

**Example**:

```java
@SpecEntity(Task.class)
public class TaskFilter implements Serializable {
  // ...

  @SpecGroup(operator = SpecOperator.OR)
  private SampleFilter sample;

  // getters and setters
}
```
