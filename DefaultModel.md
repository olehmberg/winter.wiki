# Default Data Model
The default data model provides classes to represent data and metadata with the `Record` resp. `Attribute` classes.
A `DataSet<Record,Attribute>` represents a collection of `Record`s and can also include a schema, which is a collection of `Attribute`s. These `Record` and `Attribute` classes can be replaced by any custom data model that implements the `Matchable` interface.

All collections in WInte.r implement the `Processable` interface, which enables a replaceable processing archtecture behind the matching and fusion methods. The default implementation of a `Processable` is `ProcessableCollection`, which uses a single-threaded processing model. For multi-threaded processing, load your data into a `ParallelProcessableCollection`.

The default implementation of a `DataSet` is the `HashedDataSet`, which is a `ProcessableCollection` and hence uses single-threaded processing. Analogously, the `ParallelHashedDataSet` is a `ParallelProcessableCollection` and uses multi-threaded processing.

## Loading a Dataset
WInte.r provides implementations to load data from CSV and XML files using the default data model:

1.	Reading a CSV file: The `CSVRecordReader` handles the CSV reading for the default data model and assumes that the first row contains the attribute names.
```java
// create a dataset
DataSet<Record, Attribute> data1 = new HashedDataSet<>();
// load data into the dataset
new CSVRecordReader().loadFromCSV(new File("usecase/movie/input/scifi1.csv"), data1);
```
2.	Reading an XML file: The `XMLRecordReader` handles the XML reading for the default data model and requires a map that assigns an `Attribute` to each XML Tag. Additionally, you must specify the XML tag that contains the record ids and an XPath expression the returns all records from the XML file.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<movies>
...
	<movie>
		<id>movie_list_3</id>
		<title>Alice in Wonderland</title>
		<studio>Disney</studio>
	</movie>
...
```
```java
Map<String, Attribute> nodeMapping = new HashMap<>();
nodeMapping.put("title", new Attribute("title"));
nodeMapping.put("studio", new Attribute("studio"));
new XMLRecordReader("id", nodeMapping).loadFromXML(sourceFile, "/movies/movie", dataset);
```
