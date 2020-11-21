JPA의 @AttributeOverrides와 동일한 기능을 제공하는 Annotation입니다.
__@ExcelEmbedded__, __@Merge__ 타입 객체내 선언된 __@ExcelColumn__ 이나 상속받은 값의 속성을 변경할 때 사용됩니다.

<br />

<p align="center">
  <img src="https://user-images.githubusercontent.com/30213675/99801274-19463200-2b79-11eb-8d95-f1d6aea03eb5.png" />
</p>

<br />

```java
public class BaseAuditEntity {
    @ExcelColumn(headerName = "생성자")
    private String creator;

    @ExcelColumn(headerName = "생성일자")
    @DateTimeFormat(pattern = "yyyyMMdd")
    private LocalDate createdAt;

    @ExcelColumn(headerName = "수정자")
    private String updater;

    @ExcelColumn(headerName = "수정일자")
    @DateTimeFormat(pattern = "yyyyMMdd")
    private LocalDate updatedAt;
}
```
<br />

```java
@ExcelBody(dataRowPos = 2)
@ExcelColumnOverrides({
        @ExcelColumnOverride(headerName = "생성일", index = 8, column = @ExcelColumn(headerName = "생성일자")),
        @ExcelColumnOverride(headerName = "수정일", index = 10, column = @ExcelColumn(headerName = "수정일자"))
})
public class Person extends BaseAuditEntity{
    @ExcelColumn(headerName = "이름")
    private String name;

    @Merge(headerName = "전화번호")
    private Phone phone;

    @ExcelEmbedded
    private Address address;
}
```

<br />

위 코드는 BaseAuditEntity에 속한 생성일자, 수정일자의 속성을 변경하는 예제코드입니다. 각기 다른 Excel 파일내에서 동일한 속성의 값 Type이 사용되고, Header 명과 index 위치가 다를 수 있기 때문에 속성을 재정의해서 재사용할 수 있습니다.

<br />

__@ExcelColumnOverrides__ Annotation 사용은 __@Merge__, __@ExcelEmbedded__, Parent 객체에서 사용할 수 있습니다.
