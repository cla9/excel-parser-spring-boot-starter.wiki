API 호출 방법은 크게 3가지로써, Collection 방식으로 결과를 리턴받는 방식과, Streaming 방식으로 이벤트를 통지받는 방법이 있습니다.
또한, Collection 방법은 2가지 방법으로 결과를 얻을 수 있습니다.

<br />

Collection 방법으로 Parsing하면 결과는 ExcelResultSet에 담기게 됩니다.

```java
public class ExcelResultSet<T> {
    private final List<T> items;
    private final List<ExceptionRow<T>> errors;
```

ExcelResultSet의 구조는 위와 같으며, items에는 Parsing에 성공한 Row가 담기게되고, errors에는 실패한 Row와 실패 메시지 관련 Exception 정보가 담겨있습니다.


<br />

방법1. Collection 방식(Controller Parameter로 주입)

```java
@RestController
public class SampleController {
    @PostMapping(value = "/form", consumes = MediaType.MULTIPART_FORM_DATA_VALUE)
    public ResponseEntity<ExcelResultSet<Person>> getExcelResult(@ExcelRequestBody ExcelResultSet<Person> resultSet) {
        //TODO your code
        return ResponseEntity.ok(resultSet);
    }
}

```

<br />

```java
@Target(ElementType.PARAMETER)
@Retention(RetentionPolicy.RUNTIME)
public @interface ExcelRequestBody {
    String name() default "file";
    boolean mergeHeaderCheck() default false;
}
```

<br />

__@ExcelRequestBody__ Annotation mergeHeaderCheck 옵션은 Merge Cell이 포함되었을 경우 Merge Cell을 구하는 Parsing을 한번 더 수행할 것을 요청합니다.

<br />

방법2. Collection 방식(ExcelTemplate Bean으로 추출)
```java
@RestController
public class SampleController {
    private final ExcelTemplate excelTemplate;

    public SampleController(ExcelTemplate excelTemplate) {
        this.excelTemplate = excelTemplate;
    }

    @PostMapping(value = "/form", consumes = MediaType.MULTIPART_FORM_DATA_VALUE)
    public ResponseEntity<ExcelResultSet<Person>> getExcelResult(@RequestParam("file") MultipartFile file) {
        final ExcelResultSet<Person> resultSet = excelTemplate.createResultSet(Person.class, file);
        //TODO your code
        return ResponseEntity.ok(resultSet);
    }
}
```

<br />

두번째 방법은, 등록된 ExcelTemplate Bean을 통해서 결과 Set을 가져올 수 있습니다.

<br />

방법3. Streaming 방식(ExcelTemplate Bean으로 추출)


```java
@RestController
public class SampleController {
    private final ExcelTemplate excelTemplate;

    public SampleController(ExcelTemplate excelTemplate) {
        this.excelTemplate = excelTemplate;
    }

    @PostMapping(value = "/form", consumes = MediaType.MULTIPART_FORM_DATA_VALUE)
    public ResponseEntity<Void> getExcelResult(@RequestParam("file") MultipartFile file) {
        excelTemplate.parse(Person.class, file, person-> {
            //On Success Callback
        }, error -> {
            //On Failure Callback
        });
        return ResponseEntity.status(HttpStatus.NO_CONTENT).build();
    }
}
```


세번째 방법은 Streaming 방식으로써, Callback에 비즈니스 로직을 작성하여 Parsing된 결과를 처리할 수 있습니다. 또한 실패시에도 Callback을 통해 이를 처리할 수있습니다.
