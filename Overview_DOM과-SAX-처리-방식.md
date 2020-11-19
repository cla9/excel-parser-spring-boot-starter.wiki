# DOM과 SAX 처리 방식


Apache POI 라이브러리는 DOM 방식과 SAX 방식으로 처리할 수 있도록 기능을 지원합니다.
이를 위해 먼저 DOM과 SAX 구조 차이에 대해서 알아보겠습니다.

<br />


## DOM

<p align="center">
  <img src="https://user-images.githubusercontent.com/30213675/99667537-e7b56400-2aaf-11eb-88d3-d4b2f86aa222.png" />
</p>

<br />

DOM 방식은 XML Parser가 데이터를 추출하면서, 이를 Object로 구성하여 DOM Tree를 만듭니다.
그리고 이러한 DOM 구조는 메모리에 적재되어, 향후 메모리내 계층간의 Random Access가 가능하고, 수정 및 추가등이 자유로운 장점이 있습니다.
또한, 데이터 모델이 만들어진 이후 사용자의 요청에 따라 데이터를 전달하므로 Pull 모델 방식이라고 할 수 있습니다.

<br />

반면, DOM 방식의 문제점은 구조가 메모리에 적재되어야하므로 대량의 데이터를 파싱할 경우 OOM(Out Of Memory)가 발생할 수 있습니다.

<br />

## SAX

<p align="center">
  <img src="https://user-images.githubusercontent.com/30213675/99667967-74f8b880-2ab0-11eb-8f66-76762b6767b9.png" />
</p>

<br />

SAX 방식은 DOM 구조를 만들지 않고, XML 문서를 스캔하면서 추출된 데이터에 대해서 지속적으로 이벤트를 발생시켜, 사용자 측으로 데이터를 통보하는 방식입니다.
따라서, 이는 Pull과는 반대되는 모습의 Push 모델이라고 할 수 있습니다.

<br />

별도의 자료구조는 없기 떄문에, 스캔하는 순서대로 이벤트가 발생되며, 계층간 Random Access는 불가합니다.

<br />

아래 코드는 Apache POI 라이브러리에서 제공하는 DOM 방식 파싱 코드와 SAX 방식 파싱 코드의 예입니다.

DOM 방식
```java
try {
    Workbook workbook = WorkbookFactory.create(file.getInputStream());
    Sheet sheet = workbook.getSheetAt(0);
    for(int i = 0 ; i < sheet.getPhysicalNumberOfRows() ; i++){
        final Row row = sheet.getRow(i);
        for(int j = 0; j < row.getPhysicalNumberOfCells(); j++){
            final Cell cell = row.getCell(j);
            //Business Code
        }
    }
} catch (IOException e) {
    e.printStackTrace();
}

```

<br />

SAX 방식
```java
try {
    OPCPackage pkg = OPCPackage.open(file.getInputStream());
    XSSFReader r = new XSSFReader(pkg);
    SharedStringsTable sst = r.getSharedStringsTable();
    StylesTable styles = r.getStylesTable();
    XMLReader parser = XMLHelper.newXMLReader();


    SAXSheetHandler sheetHandler = //사용자가 정의한 SAXSheetHandler(? extends DefaultHandler)
    ContentHandler handler = new XSSFSheetXMLHandler(styles, sst, sheetHandler, false);
    SAXRowHandler rowHandler = new SAXRowHandler();


    parser.setContentHandler(handler);
    try (InputStream sheet = r.getSheetsData().next()) {
        parser.parse(new InputSource(sheet));
    }
}
catch (Exception e) {
     e.printStackTrace();
}
```

위 코드에서 알 수 있듯이, DOM 방식과 SAX 방식의 구조적인 차이(Push, Pull) 및 사용 API가 다르기 때문에, 두 방식을 혼용해서 사용하기 어렵고 또한, POI 라이브러리 사용으로 인해 Boilerplate code가 발생합니다.