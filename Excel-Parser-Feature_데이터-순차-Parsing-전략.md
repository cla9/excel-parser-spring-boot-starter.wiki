__@ExcelBody__ Annotation을 제외하고, __@ExcelColumn__, __@Merge__, __@ExcelEmbedded__ 중 어떠한 Annotation도 작성되지 않는다면, 사용되는 기본 전략입니다.
즉 파일내 모든 컬럼 데이터를 순차적으로 Parsing하여 지정된 Entitiy Property에 순차적으로 주입합니다.

<br />

가령 아래와 같은 Sample 파일과, 이를 담을 Entity가 있다고 가정하겠습니다.
이때 데이터는 Entity에 명시된 순서대로 값을 주입합니다.

<br />

만약 해당 Entity가 다른 Entity를 상속 받거나, Composition 관계를 가지고 있다면, 데이터가 주입되는 순서는 다음과 같습니다.


<br />

<p align="center">
  <img src="https://user-images.githubusercontent.com/30213675/99797373-7be7ff80-2b72-11eb-8ab0-88dadba7b8bc.png" />
</p>


```java
@ExcelBody(dataRowPos = 2)
public class Person extends BaseAuditEntity{
    private String name;
    private String gender;
    private Integer age;
    private Address address;
}
```

```java
public class Address {
    private String city;
    private String street;
    private String zipCode;
}
```

```java
public class BaseAuditEntity {
    private String creator;
    @DateTimeFormat(pattern = "yyyyMMdd")
    private LocalDate createdAt;
    private String updater;
    @DateTimeFormat(pattern = "yyyyMMdd")
    private LocalDate updatedAt;
}
```

위 샘플과 같은 Excel 파일에 대하여 Entity 디자인이 위와같이 되어있다면, 아래 순서대로 차례대로 값이 주입됩니다.

<br />

<p align="center">
  <img src="https://user-images.githubusercontent.com/30213675/99959875-29574f00-2dcf-11eb-97b5-9fc88c70cf21.png" />
</p>

<br />


## Merge Header 주의사항

전체 데이터 Parsing전략은 Entity 내 어떠한 Header 정보를 담고 있지 않습니다.
따라서, Header가 여러줄에 표현된 Merge Cell이라면, @ExcelBody __HeaderRowRange__ 속성값을 반드시 채워야합니다.

<br />

```xml
<sheetData>
  //Data 
</sheetData >
<mergeCells count="2" >
    <mergeCell ref="A2:C2"/>
    <mergeCell ref="A3:A7"/>
 </mergeCells >
```

<br />

만약 읽기 전략이 SAX 방식이라면, Header 정보가 없는 상황에서 Merge Cell을 읽기 위해서는 2번의 Parsing 과정이 필요합니다.
그 이유는, XML Reader가 데이터를 읽을 때 위에서부터 순차적으로 Scan을 진행합니다. 이때 Merge Cell 정보는 Data 영역보다 나중에 위치했기 때문에 모든 데이터가 Parsing 되어야지만 Merge Cell 정보를 알 수 있습니다. 
> WorkBook 방식은 전체 데이터를 로딩한 다음에 Pull하는 방식이므로 1번만 Parsing 합니다.

<br />


그에따라 Merge Cell 정보를 알기 위해 2번의 Parsing 과정이 필요합니다.


1. Merge Cell정보 추출
2. 데이터 Parsing

<br />

Merge Cell을 구하기 위해서는 ExcelTemplate에서 API 요청 시, forceMergedHeaderRefresh 옵션을 true로 하거나, __@ExcelRequestBody__ Annotation의 mergeHeaderCheck 옵션을 true로 설정하는 방법이 있습니다.

추천하는 방법은 Merge Cell이 존재하는 Excel File을 처리하는 Entity는 순차 Parsing 전략이 아닌 __비순차 Parsing__ 전략을 사용하고, 모든 헤더에 __index__ 값을 지정하는 방법입니다.

<br />

비순차 Parsing 전략을 사용하고 __@ExcelColumn__ Annotation에 모두 index가 지정되어있으면, Merge Header를 구하기 위한 Parsing 작업을 하지 않고, Entity Annotation에 기록된 위치를 기반으로 1번만 Parsing 작업합니다.