## Index 지정

[Merge Header 주의사항](https://github.com/cla9/excel-parser-spring-boot-starter/wiki/Excel-Parser-Feature_%EB%8D%B0%EC%9D%B4%ED%84%B0-%EC%88%9C%EC%B0%A8-Parsing-%EC%A0%84%EB%9E%B5#merge-header-%EC%A3%BC%EC%9D%98%EC%82%AC%ED%95%AD) 에서 살펴봤듯이 SAX 방식에서 Merge Cell에 대해서 2번 Parsing을 피하려면, index를 지정하는 것이 좋습니다.

<br />

## @ExcelMetaCachePut

[Excel Parser 구조](https://github.com/cla9/excel-parser-spring-boot-starter/wiki/Overview_Excel-Parser-%EA%B5%AC%EC%A1%B0)에서 Pre-validation 기능이 활성화 (Default : true)되어있으면, Entity 유효성 검증을 실시합니다. 이때 Parsing 과정에서 Metadata를 생성하게 되는데, __@ExcelMetaCachePut__ ANnotation이 명시되어있으면, Cache에 저장하고, 나중에 Excel 파일을 Parsing할 때, 추가로 Entity 분석 작업을 하지 않고, Cache에 있는 Metadata를 활용하여 작업합니다.

<br />

## Pre-validation

Spring Boot 기동시, Pre-validation 기능이 기본적으로 활성화 되어있습니다. 만약 기동시간이 굉장히 중요한 시스템이라면, 상황에 따라 해당 기능을 disable 할 수 있습니다. 적용방법은 application.properties 파일에 옵션값을 통해 비활성화 할 수 있습니다.

```java
excel.entity.validation.enabled = false
```


