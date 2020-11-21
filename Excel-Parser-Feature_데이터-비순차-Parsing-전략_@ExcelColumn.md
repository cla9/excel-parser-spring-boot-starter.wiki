@ExcelColumn은 비순차 Parsing을 위해서 사용됩니다.
해당 기능을 사용함으로써, Excel 파일내 존재하는 데이터 중 필요한 컬럼의 데이터만 선별적으로 추출할 수 있습니다.
따라서, 데이터를 선별적으로 추출하기 위해서 필요한 Header 정보를 반드시 포함시켜야합니다.

<br />

```java
@Target(ElementType.FIELD)
@Retention(RetentionPolicy.RUNTIME)
public @interface ExcelColumn {
    String headerName();
    int index() default UNDECIDED;
}
```
<br />

## headerName

Excel 파일 Header명을 입력합니다. 필수 항목으로 Parsing 작업 시에, 해당 Header 명과 동일한 열에 위치한 데이터가 주입됩니다.

<p align="center">
  <img src="https://user-images.githubusercontent.com/30213675/99798784-ed28b200-2b74-11eb-9b04-cd0d3ca0ad70.png" />
</p>

<br />

```java
@ExcelBody(dataRowPos = 2)
public class Person extends BaseAuditEntity{
    @ExcelColumn(headerName = "이름")
    private String name;
    private String gender;

    @ExcelColumn(headerName = "나이")
    private Integer age;
    private Address address;
}
```
<br />

위와 같은 샘플 파일 중 이름과 나이 정보만 Parsing할 경우에는 @ExcelColumn Annotation을 추가하여, 필요한 데이터만 주입받을 수 있습니다. 이때 나머지 Property는 모두 무시됩니다. 

<br />

## index

Excel 파일내의 Header 위치를 입력합니다.

<br />

```java
@ExcelBody(dataRowPos = 2)
public class Person extends BaseAuditEntity{
    @ExcelColumn(headerName = "이름", index = 1)
    private String name;
    private String gender;

    @ExcelColumn(headerName = "나이", index = 3)
    private Integer age;
    private Address address;
}
```

<br />

## 동작원리

__@ExcelColumn__, __@Merge__, __@ExcelEmbedded__ Annotation이 포함되어있으면, Reader는 Parsing 작업시에 비순차 방법으로 진행합니다.
이때 내부적으로 Excel 파일 헤더 영역을 Parsing하는 과정에서 실제 Header명이 위치한 데이터 Column 위치와 @ExcelColumn에 기입한 Header 명을 비교하여 일치하는 Property에 값이 주입됩니다.
