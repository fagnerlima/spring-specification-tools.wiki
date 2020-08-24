Used for between conditions.

Params:

- **left**: the left property in the condition;
- **right**: the right property in the condition.

**Example**:

```java
@SpecEntity(Task.class)
public class TaskFilter implements Serializable {
  // ...

  @SpecBetween(left = "period.startDate", right = "period.endDate")
  private LocalDate date;

  // getters and setters
}
```
