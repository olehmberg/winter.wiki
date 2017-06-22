
WInte.r does not require any specific data model for its operations. All methods implemented in the MatchingEngine expect objects implementing the Matchable interface, and the DataFusionEngine methods expect objects implementing the Fusable interface.
For a quick start, you can use the default model, which has pre-implemented readers of CSV and XML files.
The default model provides simple classes to represent [Attribute](https://olehmberg.github.io/winter/javadoc/de/uni_mannheim/informatik/dws/winter/model/defaultmodel/Attribute.html)s and [Record](https://olehmberg.github.io/winter/javadoc/de/uni_mannheim/informatik/dws/winter/model/defaultmodel/Record.html)s.

In general, records are loaded into a [DataSet](https://olehmberg.github.io/winter/javadoc/de/uni_mannheim/informatik/dws/winter/model/DataSet.html), which contains records and their schema, represented by attributes.
Two implementations of a dataset are already provided: the [HashedDataSet](https://olehmberg.github.io/winter/javadoc/de/uni_mannheim/informatik/dws/winter/model/HashedDataSet.html) and the [ParallelHashDataSet](https://olehmberg.github.io/winter/javadoc/de/uni_mannheim/informatik/dws/winter/model/ParallelHashedDataSet.html).

## Records and Attributes
The [Record](https://olehmberg.github.io/winter/javadoc/de/uni_mannheim/informatik/dws/winter/model/defaultmodel/Record.html) class represents records in a dataset. It implements both the `Matchable` and `Fusible` interfaces.
The record class can manage attributes with atomic values and attributes with lists of values.
To access values, you need to define attributes and pass them to the `setValue`/`getValue` or `setList`/`getList` methods.

The [Attribute](https://olehmberg.github.io/winter/javadoc/de/uni_mannheim/informatik/dws/winter/model/defaultmodel/Attribute.html) class represents attributes in a dataset. It implements the `Matchable` interface.
The only data that an attribute has is its name.

```java
	Attribute name = new Attribute("name");
	Attribute phoneNumbers = new Attribute("phoneNumbers");

	Record record = new Record("record1");
	record.setValue(name, "the name of the entity");
	record.setList(phoneNumbers, Arrays.toList(
		new String[] {
			"001",
			"002",
			"003"
		}));

	System.out.println(String.format("Name: %s", record.getValue(name)));
	for(String pn : record.getList(phoneNumbers)) {
		System.out.println(pn);
	}
```

```
Output:
	Name: the name of the entity
	001
	002
	003
```

## Collections

All collections in WInte.r implement the [Processable](https://olehmberg.github.io/winter/javadoc/de/uni_mannheim/informatik/dws/winter/processing/Processable.html) interface, which enables a replaceable processing archtecture behind the matching and fusion methods. The default implementation of a `Processable` is [ProcessableCollection](https://olehmberg.github.io/winter/javadoc/de/uni_mannheim/informatik/dws/winter/processing/ProcessableCollection.html), which uses a single-threaded processing model. For multi-threaded processing, load your data into a [ParallelProcessableCollection](https://olehmberg.github.io/winter/javadoc/de/uni_mannheim/informatik/dws/winter/processing/parallel/ParallelProcessableCollection.html).

To access the elements in a `Processable` use the `get()` function, which returns a java `Collection`.

```java
Processable<String> myProcessable = new ProcessableCollection<>();
myProcessable.add("a");
myProcessable.add("bb");
myProcessable.add("ccc");
for(String element : myProcessable.get()) {
	System.out.println(element);
}
```
```
Output:
	a
	bb
	ccc
```

**Note**: All implementations in WInte.r use the methods defined in `Processable` to manipulate data. If you need to optimise for performance, you should consider defining you own `Processable` with custom implementations of the processing operations.

```java
Processable<String> myProcessable = new ProcessableCollection<>();
myProcessable.add("a");
myProcessable.add("bb");
myProcessable.add("ccc");
myProcessable.add("a");
myProcessable.add("bb");
myProcessable.add("ccc");
String result = myProcessable
				.distinct()
				.filter((s)->s.length()>1)
				.take(1)
				.firstOrNull();
System.out.println(result);
```
```
Output:
	bb
```

## Datasets

The default implementation of a [DataSet](https://olehmberg.github.io/winter/javadoc/de/uni_mannheim/informatik/dws/winter/model/DataSet.html) is the [HashedDataSet](https://olehmberg.github.io/winter/javadoc/de/uni_mannheim/informatik/dws/winter/model/HashedDataSet.html), which is a `ProcessableCollection` and hence uses single-threaded processing. Analogously, the [ParallelHashedDataSet](https://olehmberg.github.io/winter/javadoc/de/uni_mannheim/informatik/dws/winter/model/ParallelHashedDataSet.html) is a `ParallelProcessableCollection` and uses multi-threaded processing.

Datasets can store records and metadata, i.e., attributes.
To access the metadata, use the `getSchema()` function, which returns another dataset with the metadata (you could actually manage another level of metadata by calling `getSchema()` on the metadataset).

## Loading a Dataset
WInte.r provides implementations to load data from CSV and XML files using the default data model:

### CSV
Reading a CSV file: The [CSVRecordReader](https://olehmberg.github.io/winter/javadoc/de/uni_mannheim/informatik/dws/winter/model/defaultmodel/CSVRecordReader.html) handles the CSV reading for the default data model and assumes that the first row contains the attribute names. You must specify the index of the column that contains the unique identifier in the constructor (if none exists, use -1).

```java
// create a dataset
DataSet<Record, Attribute> data1 = new HashedDataSet<>();
// load data into the dataset
new CSVRecordReader(0).loadFromCSV(new File("usecase/movie/input/scifi1.csv"), data1);
```
If no header row is available, a mapping can be provided to connect an attribute to a column.

```java
// generate mapping
Map<String, Attribute> columnMappingITunes = new HashMap<>();

columnMappingITunes.put("1", iTunesSong.PAGE);
columnMappingITunes.put("2", iTunesSong.URI0);
columnMappingITunes.put("3", iTunesSong.URI1);
columnMappingITunes.put("4", iTunesSong.URI2);
columnMappingITunes.put("5", iTunesSong.URI3);
columnMappingITunes.put("6", iTunesSong.POSITION);
columnMappingITunes.put("7", iTunesSong.NAME);
columnMappingITunes.put("8", iTunesSong.ARTIST);
columnMappingITunes.put("9", iTunesSong.TIME);

// load data
DataSet<Record, Attribute> dataITunes = new HashedDataSet<>();
new CSVRecordReader(0, columnMappingITunes).loadFromCSV(new File("usecase/itunes/input/itunes.csv"),
				dataITunes);
```

### XML
Reading an XML file: The [XMLRecordReader](https://olehmberg.github.io/winter/javadoc/de/uni_mannheim/informatik/dws/winter/model/defaultmodel/XMLRecordReader.html) handles the XML reading for the default data model and requires a map that assigns an `Attribute` to each XML Tag. Additionally, you must specify the XML tag that contains the record ids and an XPath expression the returns all records from the XML file.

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
