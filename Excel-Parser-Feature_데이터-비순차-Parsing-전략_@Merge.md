__@Merge__ Annotation은 비순차 Parsing 방법에서 Merge Cell 정보를 표현하기 위해 사용됩니다.
가령 아래와 같이 Header 정보가 여러 줄에 표현되어있고, 중간에 Merge Cell이 존재한다면, 이를 표현하기 위해 사용됩니다.

<br />

<p align="center">
  <img src="https://user-images.githubusercontent.com/30213675/99800509-d041ae00-2b77-11eb-9e22-2a2f0e445b84.png" />
</p>

<br />

```java
@ExcelBody(dataRowPos = 2)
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

```java
public class Phone {
    @ExcelColumn(headerName = "집전화번호")
    private String telPhone;

    @ExcelColumn(headerName = "휴대전화번호")
    private String cellPhone;
}
```

<br />

비순차 방식을 사용하는 경우 __@ExcelBody__ Annotation에 headerRowRange가 입력되지 않으면, @Merge Annotation 기준으로 Header Row 범위가 결정됩니다. 가령 위 예시의 경우에는 __@Merge__ Annotation이 1단계만 적용되어있으므로, 내부적으로 headerRowRange의 범위는 2로 측정됩니다.
따라서, heaer 끝이 data 시작 이치 바로 직전에 존재한다면, headerRowRange 값을 입력하지 않아도 자동으로 계산됩니다.

<br />

__@Merge__ Annotation을 사용하는 SAX Reader는 Merge Cell 정보를 얻기 위해 구조적으로 2번 XML을 Parsing 해야됩니다.
> 자세한 내용은 [Merge Header 주의사항](https://github.com/cla9/excel-parser-spring-boot-starter/wiki/Excel-Parser-Feature_%EB%8D%B0%EC%9D%B4%ED%84%B0-%EC%88%9C%EC%B0%A8-Parsing-%EC%A0%84%EB%9E%B5#merge-header-%EC%A3%BC%EC%9D%98%EC%82%AC%ED%95%AD)을 참고바랍니다.

<br />

2번 Parsing을 방지하고 싶다면, 모든 @ExcelColumn에 index를 지정하면 됩니다. 모든 @ExcelColumn에 index가 지정되어있으면, Excel 파일을 Parsing할 때, 파일내 Header 정보를 사용하지 않고, Entity에 명시된 Header 정보만을 사용하므로 1번만 Parsing합니다.

> 가급적 index를 명시하는 것이 좋습니다.



