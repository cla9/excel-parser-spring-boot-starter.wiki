__@ExcelConvert__ Annotation은 Excel Column의 값을 변경하여 Property에 주입하고 싶을 때 사용하는 기능으로 JPA의 @Convert 기능과 유사합니다.

<p align="center">
  <img src="https://user-images.githubusercontent.com/30213675/99890114-61f80b00-2c9f-11eb-924e-b336e0287c6e.png" />
</p>

<br />

```java
public enum Gender {
    MALE,FEMALE
}
```

가령, 위 예시와 같이 Excel File에는 남,여로 표시되었지만 프로그램에서는 enum 값으로 관리하여 값매핑이 필요할 경우 사용할 수 있습니다.

<br />


```java
@ExcelConverter
public class GenderConverter implements ExcelColumnConverter<Gender, String> {

    @Override
    public Gender convertToEntityAttribute(String data) {
        return data.equals("남") ? Gender.MALE : Gender.FEMALE;
    }
}

```

__@ExcelConvert__ 기능을 사용하기 위해서는 ExcelColumnConverter interface를 반드시 상속받아야 합니다. 이때 2개의 Type Argument를 지정하는데, 첫번째는 주입 대상의 Type을 지정하며, 두번째 항목은 실제 File에서 읽은 값 타임을 지정합니다.


<br />

```java
@ExcelBody(dataRowPos = 3, type = ReaderType.SAX,
        headerRowRange = @RowRange(start = 1, end = 2))
@Getter
public class SampleDTO {
    @ExcelColumn(headerName = "이름")
    private String name;


    @ExcelColumn(headerName = "성별")
    @ExcelConvert(converter = GenderConverter.class)
    private Gender gender;
}
```

<br />

만약 ExcelColumnConverter의 subclass가 아니라면, 실제 데이터 Parsing 단계에서 Exception이 발생합니다.

