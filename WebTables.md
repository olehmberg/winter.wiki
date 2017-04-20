# Working with Web Tables

Web Tables are tables that were extracted from HTML pages. Large corpora of such tables are provided by the [Web Data Commons Project](http://www.webdatacommons.org/webtables/index.html). WInte.r includes parsers for both formats of Web Tables published by WDC (CSV and JSON). Further, methods for header detection, data type detection and subject column detection are provided.

## Reading / Writing Tables

Tables are represented by the `Table` class and can be loaded using a `TableParser`.

Reading/Writing a CSV table:

```java
// read the table
CsvTableParser csvParser = new CsvTableParser();
Table t = csvParser.parseTable(pFilePath);
// write the table
CSVTableWriter csvWriter = new CSVTableWriter();
file = csvWriter.write(t, file);

```

Reading/Writing a JSON table:

```java
// read the table
JsonTableParser jsonParser = new JsonTableParser();		
Table t = jsonParser.parseTable(pFilePath);
// write the table
JSONTableWriter jsonWriter = new JSONTableWriter();
file = jsonWriter.write(t, file);
```

## Detecting Data Types
The `TableParser`s internally use a type detection to determine the data types of the columns in the table. The default type detection is the `TypeGuesser`, which uses pattern-matching rules to determine the data types. Alternatively, the ` TypeClassifier` uses machine learning for the type detection. You can specify one of these two detectors by passing them to the constructor of your `TableParser`. By implementing the interface `TypeDetector`, you can define a custom type detector.

```java
CsvTableParser csvParser = new CsvTableParser(new TypeClassifier());
JsonTableParser jsonParser = new JsonTableParser(new TypeClassifier());
```

## Detecting Header Rows
The `TableParser`s automatically apply a header detection and use the detected header to set the column headers. Column headers can be accesses using the `Table`s `getSchema()` function.

```java
TableSchema schema = t.getSchema();

for(int i = 0; i < schema.getSize(); i++){
  System.out.println(schema.get(i).getHeader());
}
```

To change the header detection method, implement the `TableHeaderDetector` interface and assign it to your `TableParser` using the `setTableHeaderDetector` method before parsing a table.

```java
csvParser.setTableHeaderDetector(new <your TableHeaderDetector>);
```

## Detect the entity label column / subject column
To detect the entity label column, call the identifyKey method of a Table object:

```java
CsvTableParser csvParser = new CsvTableParser();
Table t = csvParser.parseTable(pFilePath);
t.identifyKey(0.9);
TableColumn entityLabel = t.getKey();
```

## Access the Table Data
The following code prints a table including some meta-data like the number of rows & columns and the detected entity label column:

```java
JsonTableParser p = new JsonTableParser();
Table t = p.parseTable(f);

System.out.println(String.format("* # Columns: %d", t.getColumns().size()));
System.out.println(String.format("* # Rows: %d", t.getRows().size()));
System.out.println(String.format("* Entity-Label Column: %s",
  t.getKey()==null ? "?" : t.getKey().getHeader()));
```

Print the table schema (all column names including column index and data type):
```java
for(TableColumn c : t.getColumns()) {
  System.out.println(String.format("[%d] %s (%s)",
    c.getColumnIndex(),
    c.getHeader(),
    c.getDataType()));
}
```

Print all rows including their row number (with a maximum column width of 20 characters):
```java
for(TableRow r : t.getRows()) {
  System.out.println(String.format("[%d] %s",
    r.getRowNumber(),
    r.format(20)));
}
```
