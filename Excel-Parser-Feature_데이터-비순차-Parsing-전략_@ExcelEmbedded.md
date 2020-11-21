Primitive 혹은 String 타입이 아닌 사용자가 정의한 새로운 값 Type을 만들 때, JPA에서는 @Embedded Annotation을 사용합니다.
이러한 @Embedded를 사용하게되면, 동일한 값 Type 사용에 대한 재사용성을 높일 수 있으며, 응집도 또한 높아지는 장점이 있습니다.

<br />

__@ExcelEmbedded__ Annotation은 비순차 Parsing을 수행함에 있어, JPA와 동일한 기능을 제공합니다.

<br />

가령 아래와 같이 Excell 샘플 데이터가 있을 경우 시/도, 도로명, 우편번호는 주소라는 새로운 값으로 표현될 수 있습니다.
따라서 Entity에 Embedded 타입을 적용하여 설계할 수 있습니다.

<br />

<p align="center">
  <img src="https://user-images.githubusercontent.com/30213675/99799646-5957e580-2b76-11eb-870c-7b7e3bbf620c.png" />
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

    @ExcelEmbedded
    private Address address;
}
```

<br />

```java
public class Address {
    @ExcelColumn(headerName = "시/도")
    private String city;

    @ExcelColumn(headerName = "도로명")
    private String street;

    @ExcelColumn(headerName = "우편번호")
    private String zipCode;
}
```




