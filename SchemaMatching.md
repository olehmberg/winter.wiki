# Schema Matching

## Label-based schema matching
Label-based schema matching aligns the attributes of two datasets based on their names (labels).
1.	Load two datasets from CSV files using the default model

```java
// load data
DataSet<Record, Attribute> data1 = new HashedDataSet<>();
new CSVRecordReader(0).loadFromCSV(new File("scifi1.csv"), data1);
DataSet<Record, Attribute> data2 = new HashedDataSet<>();
new CSVRecordReader(0).loadFromCSV(new File("scifi2.csv"), data2);
```

2.	Initialise the matching engine and run the label-based schema matching

```java
// Initialize Matching Engine
MatchingEngine<Record, Attribute> engine = new MatchingEngine<>();

Processable<Correspondence<Attribute, Record>> correspondences
  = engine.runLabelBasedSchemaMatching(data1.getSchema(), data2.getSchema(), new LabelComparatorJaccard(), 0.5);
```

3.	The result is the alignment/mapping represented by correspondences between the attributes

```java
// print results
for(Correspondence<Attribute, Record> cor : correspondences.get()) {
	System.out.println(String.format("'%s' <-> '%s' (%.4f)", cor.getFirstRecord().getName(), cor.getSecondRecord().getName(), cor.getSimilarityScore()));
}
```

## Instance-based schema matching
Instance-based schema matching aligns the attributes of two datasets based on their values.
1.	Load two datasets from CSV files using the default model

```java
// load data
DataSet<Record, Attribute> data1 = new HashedDataSet<>();
new CSVRecordReader(-1).loadFromCSV(new File("usecase/movie/input/scifi1.csv"), data1);
DataSet<Record, Attribute> data2 = new HashedDataSet<>();
new CSVRecordReader(-1).loadFromCSV(new File("usecase/movie/input/scifi2.csv"), data2);
```

2.	Initialise the matching engine

```java
// Initialize Matching Engine
MatchingEngine<Record, Attribute> engine = new MatchingEngine<>();
```

3.	Define a blocker that uses the attribute values to create pairs potentially matching attributes.

```java
// define a blocker that uses the attribute values to generate pairs
InstanceBasedSchemaBlocker<Record, Attribute, MatchableValue> blocker
  = new InstanceBasedSchemaBlocker<>(
    new AttributeValueGenerator(data1.getSchema()),
    new AttributeValueGenerator(data2.getSchema()));
```

4.	Define an aggregator that calculates a similarity score based on all matching values between an attribute combination

```java
// to calculate the similarity score, aggregate the pairs by counting and normalise with the number of record in the smaller dataset (= the maximum number of records that can match)
VotingAggregator<Attribute, MatchableValue> aggregator
  = new VotingAggregator<>(
    false,
    Math.min(data1.size(), data2.size()),
    0.0);
```

5.	Run the instance-based schema matching via the matching engine

```java
// run the matching
Processable<Correspondence<Attribute, MatchableValue>> correspondences
= engine.runInstanceBasedSchemaMatching(data1, data2, blocker, aggregator);
```

6.	Finally, print the results to the console		

```java
// print results
for(Correspondence<Attribute, MatchableValue> cor : correspondences.get()) {
  System.out.println(String.format("'%s' <-> '%s' (%.4f)",
    cor.getFirstRecord().getName(),
    cor.getSecondRecord().getName(),
    cor.getSimilarityScore()));
}
```

## Duplicate-based schema matching
1.	Load two datasets with different schemas and overlapping records.

```java
// load data
DataSet<Record, Attribute> data1 = new HashedDataSet<>();
new CSVRecordReader().loadFromCSV(new File("usecase/movie/input/scifi1.csv"), data1);
DataSet<Record, Attribute> data2 = new HashedDataSet<>();
new CSVRecordReader().loadFromCSV(new File("usecase/movie/input/scifi2.csv"), data2);
```

2.	Create a set of duplicates. For simplicity, assume the duplicates have the same ID value in both datasets.

```java
// create duplicates based on the record id (first column in both files)
LinearCombinationMatchingRule<Record, Attribute> duplicateRule = new LinearCombinationMatchingRule<>(1.0);
duplicateRule.addComparator((r1,r2,c) -> r1.getValue(data1.getAttribute("0")).equals(r2.getValue(data2.getAttribute("0"))) ? 1.0 : 0.0, 1.0);
```

3.	Initialise the matching engine and create the duplicates		

```java
// Initialize Matching Engine
MatchingEngine<Record, Attribute> engine = new MatchingEngine<>();

// create the duplicates
Result<Correspondence<Record, Attribute>> duplicates = engine.runIdentityResolution(data1, data2, null, duplicateRule, new NoBlocker<>());
```

4.	Define the rule for duplicate-based schema matching. Here, the similarity function only accepts exact matches.		

```java
// define the schema matching rule
SchemaMatchingRuleWithVoting<Record, Attribute, Attribute> schemaRule = new DuplicateBasedSchemaMatchingRule<>(
	(a1,a2,c) -> {
		String value1 = c.getFirstRecord().getValue(a1);
		String value2 = c.getSecondRecord().getValue(a2);

		if(value1!=null && value2!=null && value1.equals(value2)) {
			return 1.0;
		} else {
			return 0.0;
		}
	}
, 1.0);
```

5.	Run the matching with the just defined rule.

```java
// Execute the matching
Result<Correspondence<Attribute, Record>> correspondences = engine.runDuplicateBasedSchemaMatching(data1.getSchema(), data2.getSchema(), duplicates, schemaRule);
```

6.	And print the results to the console		

```java
// print results
for(Correspondence<Attribute, Record> cor : correspondences.get()) {
	System.out.println(
String.format("'%s' <-> '%s' (%.4f)",
cor.getFirstRecord().getName(),
cor.getSecondRecord().getName(),
cor.getSimilarityScore()));
}
```
