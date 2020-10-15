# A binding annotation's Javadoc should describe the corresponding binding

To document a binding annotation, describe the corresponding bound value, for
example:

```java
/**
 * A {@code @UserEmail String} is an injectable value of the logged-in user's
 * email address, or {@code null} if unknown.
 */
@Qualifier
@Retention(RetentionPolicy.RUNTIME)
public @interface UserEmail {
  UserRole value() default UserRole.EFFECTIVE;
}
```

