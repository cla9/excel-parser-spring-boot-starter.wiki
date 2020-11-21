Excel Parser에서는 POI 라이브러리의 두 가지 방식에 대한 추상화된 API를 제공합니다. Excel 읽기 작업으로 제공되는 API 스펙은 다음과 같습니다.

<br />


```java

public interface Reader<T> {
    /**
     * Create result set excel result set.
     *
     * @param multipartFile the multipart file
     * @return the excel result set
     */
    ExcelResultSet<T> createResultSet(final MultipartFile multipartFile);

    /**
     * Create result set excel result set.
     *
     * @param multipartFile            the multipart file
     * @param forceMergedHeaderRefresh the force merged header refresh
     * @return the excel result set
     */
    ExcelResultSet<T> createResultSet(final MultipartFile multipartFile, final boolean forceMergedHeaderRefresh);

    /**
     * Parse.
     *
     * @param multipartFile     the multipart file
     * @param onSuccessConsumer the on success consumer
     * @param onErrorConsumer   the on error consumer
     */
    void parse(final  MultipartFile multipartFile,
                      final Consumer<T> onSuccessConsumer,
                      final Consumer<ExcelRowException> onErrorConsumer);

    /**
     * Parse.
     *
     * @param multipartFile            the multipart file
     * @param onSuccessConsumer        the on success consumer
     * @param onErrorConsumer          the on error consumer
     * @param forceMergedHeaderRefresh the force merged header refresh
     */
    void parse(final  MultipartFile multipartFile,
               final Consumer<T> onSuccessConsumer,
               final Consumer<ExcelRowException> onErrorConsumer, final boolean forceMergedHeaderRefresh);
}

```

Excel Parser에서는 위와 같은 기본 스펙을 기반으로 다음과 같이 동작합니다.
위 API에서 forceMergedHeaderRefresh는 Merge Cell 영역을 구하기 위해 추가 Parsing을 강제하는 옵션입니다. 이와 관련된 내용은 [Merge Header 주의사항](https://github.com/cla9/excel-parser-spring-boot-starter/wiki/Excel-Parser-Feature_%EB%8D%B0%EC%9D%B4%ED%84%B0-%EC%88%9C%EC%B0%A8-Parsing-%EC%A0%84%EB%9E%B5#merge-header-%EC%A3%BC%EC%9D%98%EC%82%AC%ED%95%AD)을 참고하시기 바랍니다.

<br />

<p align="center">
  <img src="https://user-images.githubusercontent.com/30213675/99670994-bf7c3400-2ab4-11eb-85ea-ace05f115f28.png" />
</p>


<br />


API가 호출되면, ReaderFactory는 @ExcelBody Annotation에 지정된 처리 방식(Default : SAX 방식)에 기반하여 이를 처리할 Reader를 생성합니다.
이때, DOM 방식에 대한 처리는 WorkBookReader가 담당하고, SAX 방식 처리는 SAXReader가 담당합니다.

<br />

만약 Reader 생성 과정에서 ExcelMetadata가 Cache에 저장되어 있다면, Entity 클래스를 분석하지 않고, Cache로부터 저장된 Metadata를 불러와서 작업을 처리합니다.
반면, Cache에 저장되어있지 않다면, Reader 생성과 동시에 EntityParser에 의하여 Entity 클래스를 분석하여, Meta 정보를 얻습니다.

<br />

Metadata를 기준으로 Reader는 데이터 Parsing 작업을 수행하며, 1개의 Row씩 사용자가 지정한 Entity 클래스 생성 및 주입합니다.
이 작업은 EntityInstantiator가 담당하며, JSR-303 Bean Validation 관련 Annotation이 존재하면 유효성 검증을 진행합니다.

```java
public class ExceptionRow<T> {
    private final T row;
    private final List<ErrorInfo> errors;
```

<br />

만약 이 과정에서 Exception이 발생하거나 유효성 검증에 실패하게 되는 경우, Steraming 방식에서는 이를 Error Callback으로 리턴하고, Collection 방식에서는 Errors 객채에 실패 메시지와 Row 데이터를 적재합니다.

## 지원 타입

<br />

Primitive(Wrapper) 타입이나, String 그리고 JSR310 관련 타입(LocalDate, LocalTime, LocalDateTime, ZonedDateTime, OffsetDateTime, OffsetTime)을 지원합니다.
날짜 관련 타입의 경우에는 __@DateTimeFormat__ Annotation이 반드시 필요합니다.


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
