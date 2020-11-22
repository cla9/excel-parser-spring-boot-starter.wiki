Excel Parser는 JSR-303 제약조건 Validation 기능을 제공합니다.

```java
@ExcelBody(dataRowPos = 3)
public class Person {
    @ExcelColumn(headerName = "이름")
    @NotEmpty
    @NotNull
    private String name;
}

```

<br />

가령 위와 같이 @NotNull, @NotEmpty 제약조건 Annotation이 있으면, Validation 실패시에 Error가 발생하여 Collection의 경우 Errors 리스트에 포함되고, Streaming 방식의 경우에는 ErrorCallback으로 통지됩니다.


<br />

<p align="center">
  <img src="https://user-images.githubusercontent.com/30213675/99904514-96ef7680-2d0e-11eb-9a4e-75e0da223fd0.png" />
</p>


<br />


```java
@ExcelBody(dataRowPos = 3)
public class Person extends BaseAuditEntity {
    @ExcelColumn(headerName = "이름")
    @NameExistence
    private String name;
}

```

```java
@Documented
@Constraint(validatedBy = NameExistenceValidator.class)
@Target({ElementType.METHOD, ElementType.FIELD})
@Retention(RetentionPolicy.RUNTIME)
public @interface NameExistence {
    String message() default "Name doesn't exist";
    Class<?>[] groups() default {};
    Class<? extends Payload>[] payload() default {};
}
```

```java
@Component
public class NameExistenceValidator implements ConstraintValidator<NameExistence, String> {
   public boolean isValid(String obj, ConstraintValidatorContext context) {
      //your code
      return !"Kevin".equals(obj);
   }
}
```

<br />

<p align="center">
  <img src="https://user-images.githubusercontent.com/30213675/99904622-5b08e100-2d0f-11eb-953d-d4f5181abd2f.png" />
</p>

<br />


위 코드는 이름이 Kevin일 경우에는 Error가 발생하는 CustomValidator를 적용한 예제입니다. 데이터 Parsing 시에 Kevin 데이터는 Constraint Violation으로 인하여 errors 리스트에 포함됩니다.



