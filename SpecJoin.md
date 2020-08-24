Used for indicate a join query.

**Example**:

```java
@SpecEntity(Task.class)
public class TaskFilter implements Serializable {
  // ...

  @SpecJoin
  @SpecField("tags.id")
  private Long tagId;

  @SpecJoin
  @SpecField(value = "tags.description", operation = SpecOperation.LIKE_IGNORE_CASE)
  private Long tagDescription;

  // getters and setters
}
```
