ExcelBody Annotation은 Excel Parser를 사용하기 위해서는 필수적으로 작성해야합니다.
해당 Annotation에는 Excel Parser가 실제 파일을 Parsing 하는데 있어 요구되는 필수 메타 정보가 담겨있습니다.

```java
@Target(ElementType.TYPE)
@Retention(RetentionPolicy.RUNTIME)
public @interface ExcelBody {
    String sheetName() default "";
    int dataRowPos() default UNDECIDED;
    int headerRowPos() default UNDECIDED;
    RowRange[] headerRowRange() default {};
    RowRange[] dataRowRange() default {};
    Class<? extends ExcelMessageRepository> messageSource() default DefaultMessageRepository.class;
    ReaderType type() default ReaderType.SAX;
}
```

<br />

## sheetName

특정 sheet를 파싱하고자 할때 sheet 명을 입력합니다.

<br />


## dataRowPos

엑셀 파일마다 데이터 시작위치가 다르기 때문에, 정확한 Parsing 작업을 위해서는 데이터 시작 Row의 위치를 알아야 합니다. 해당 옵션을 통해 데이터의 시작 위치를 지정할 수 있습니다.

<br />


아래 예시의 경우 데이터가 3번째 Row부터 시작된다고 가정했을 때 이를 지정하는 방법에 대한 예제 코드입니다.
```java
@ExcelBody(dataRowpos = 3)
```

> dataRowPos 혹은 dataRowRange 둘 중 하나는 반드시 지정되어야 합니다.

<br />


## headerRowRange

Header가 여러줄에 걸쳐 표현되었을 경우, 사용되는 속성입니다. 순차 Parsing 전략을 사용하고 Header가 여러줄에 표현되어있따면, 정확한 Parsing 정보를 제공하기 위해 해당 속성 값을 지정해야합니다.

<br />

아래 예시의 경우 헤더 Row가 2줄일 경우 이를 표현하는 방법입니다.

<br />

<p align="center">
  <img src="https://user-images.githubusercontent.com/30213675/99794535-a4b9c600-2b6d-11eb-9404-b9509dfe00a3.png" />
</p>


```java
@ExcelBody(dataRowPos = 3,
           headerRowRange = @RowRange(start = 1, end = 2))
```


## dataRowRange

전체 데이터 중 특정 Row 데이터 범위만 Parsing하고 싶을 경우 해당 옵션을 통해 범위를 지정할 수 있습니다.

<p align="center">
  <img src="https://user-images.githubusercontent.com/30213675/99794728-f8c4aa80-2b6d-11eb-94d1-cc1492907afb.png" />
</p>

<br />

```java
@ExcelBody(dataRowPos = 3,
           dataRowRange = @RowRange(start = 4, end = 5))
```

<br />

위 코드의 경우 전체 데이터 중에 4~5번째 Row의 데이터 범위의 데이터만 통지받습니다.

## messageSource

비순차 데이터 Parsing 전략을 사용할 때, Entity 내 Header 및 index 번호를 취합한 결과와 실제 파일의 Header 정보를 읽고난 다음 이를 비교하여, 지정된 Property로 데이터를 주입합니다. 만약 Excel file Header 명이 다국어를 지원해야하는 경우나 Header 명을 DB에서 코드로써 관리하는 경우 변환 작업이 필요할 수 있습니다. 이때 messageSource를 사용하여 다국어 처리 및 코드 변환처리가 가능합니다.

<br />

<p align="center">
  <img src="https://user-images.githubusercontent.com/30213675/99795912-ed727e80-2b6f-11eb-9468-91b8d978d74f.png" />
</p>

<br />

```java
@ExcelBody(dataRowPos = 2, messageSource = PersonMessageConverter.class)
public class Person {
    @ExcelColumn(headerName = "CODE01")
    private String name;

    @ExcelColumn(headerName = "CODE02")
    private String gender;

    @ExcelColumn(headerName = "CODE03")
    private Integer age;
}


@Repository
public class PersonMessageConverter implements ExcelMessageRepository {
    //Your Code
    @Override
    public String getMessage(String code) {
        //Your code
        return code;
    }
}

```

## type

ReaderFactory로부터 Reader를 생성할 때, SAX 방식을 사용할지 혹은 DOM 방식을 사용할지 지정합니다. 아무 값도 입력하지 않았을 경우 사용되는 기본 읽기 전략은 SAX 방식입니다.
자세한 내용은 [Excel-Parser-구조](https://github.com/cla9/excel-parser-spring-boot-starter/wiki/Overview_Excel-Parser-구조)를 참고 바랍니다.
