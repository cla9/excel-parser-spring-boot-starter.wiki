Excel Parser에서는 날짜와 관련해서 6개 Type을 적용할 수 있으며, 대상은 다음과 같습니다.

- LocalDate
- LocalTime
- LocalDateTime
- ZonedDateTime
- OffsetDateTime
- OffsetTime

이는 java.time (JSR-310) 관련 데이터 타입 목록입니다. 이때, Excel File의 날짜 Format은 File 별로 상이하기 때문에, 날짜 Type에 값을 주입받기 위해서는 Format 변환이 필요합니다. 따라서 Spring에서 제공하는 __@DateTimeFormat__ Annotation 을 사용하여 형을 지정해야하며, 그렇지 않을 경우 Exception이 발생합니다.

<br />

<p align="center">
  <img src="https://user-images.githubusercontent.com/30213675/99890516-72aa8000-2ca3-11eb-845c-d080b6692bbf.png" />
</p>

<br />


```java
public class BaseAuditEntity {

    @ExcelColumn(headerName = "생성일")
    @DateTimeFormat(pattern = "yyyyMMdd")
    private LocalDate createdAt;

    @ExcelColumn(headerName = "수정일")
    @DateTimeFormat(pattern = "yyyyMMdd")
    private LocalDate updatedAt;
}

```

<br />

위 코드는 생성일자, 수정일에 대한 @DateTimeFormat 사용 예시이며, 관련 내용은 [Spring documentation](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/format/annotation/DateTimeFormat.html)에서 확인 할 수 있습니다.
