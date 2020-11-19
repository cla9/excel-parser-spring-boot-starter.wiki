Excel Parser는 jcenter와 maven central에 라이브러리가 업로드되어 있으며, 다음과 같은 설정으로 import할 수 있습니다. 

<br />

build.gradle

```groovy
dependencies {
    implementation 'com.github.cla9:excel-parser-spring-boot-starter:1.0.0'
}
```

<br />

pom.xml

```xml
<dependency>
  <groupId>com.github.cla9</groupId>
  <artifactId>excel-parser-spring-boot-autoconfigure</artifactId>
  <version>1.0.0</version>
</dependency>
```
<br />

의존성 설정이 완료된 후 Spring Boot를 기동하면, Excel Parser 자동 설정에 따라 기동됩니다.


```java
@Configuration
@EnableExcelEntityScan(basePackageClasses = ExcelTestApplication.class)
public class AppConfig {
}
```
<br />

위와 같이 @EnableExcelEntityScan Annotation이 사용자 @Configuration 클래스에 지정되어있으면, 해당 package에 명시된 하위 폴더내에 존재하는 @ExcelBody Entity 클래스를 탐색합니다.
<br />
> @EnableExcelEntitiyScan Annotation이 붙어있지 않은 경우는 Spring Boot의 basePackage 하위를 탐색하게 됩니다.
<br />

이 과정에서 Entity 클래스 헤더의 유효성 검증 및 Parsing 트리를 생성합니다. 이때 유효성 검증 내역은 다음과 같습니다.

<br />

1. Entity내 Circular Dependency가 존재하지 않는가?
2. dataRowPos 혹은 dataRowRange 중 하나가 지정되어있지 않는가?
3. dataRowPos, dataRowRange 두개중 하나만 지정되어있는가?
4. data 영역과 header 영역이 겹치지 않는가?
5. Header명이 동일한 컬럼이 여러개 있을 경우 index가 지정되어있는가?
6. 동일한 index가 지정된 entry가 존재하는가?
7. RowRange가 입력되었을 때, start가 end보다 작은가?

<br />

기동시 위와 같은 유효성 검증 내역을 통과하지 못하면, Exception이 발생되며 프로그램을 종료합니다.

<br />

반면, 유효성 검증을 통과하고 Entity에 @ExcelMetaCachePut Annotation이 존재한다면, Parsing 트리를 만드는 과정에서 생성된 Metadata를 Cache에 등록합니다.
Cache에 등록된 Metadata는 [이전 문서](https://github.com/cla9/excel-parser-spring-boot-starter/wiki/Overview_Excel-Parser-%EA%B5%AC%EC%A1%B0)에서 설명하였듯이, Excel Parsing 요청이 왔을 때 이를 활용합니다.

<br />

만약 Spring Boot 기동시에, 이러한 Entity 유효성 검사를 진행하고 싶지 않다면, application.properties 파일에서 옵션을 통해 해제할 수 있습니다.

<br />

```java
excel.entity.validation.enabled=false
```