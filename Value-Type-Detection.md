# Approach
WInte.r provides services for value type detection. As an evaluation for its accuracy, this wiki page provides an overview of the value type detectors performance on this [test dataset](https://github.com/olehmberg/winter/blob/ValueTypeDetection/winter-framework/testdata/ValueTypeDetection/triples.csv). All values in this test data set were manually annotaed to evaluate the performance.

# Process description
1. The choosen integer & date values is extracted manually from the [test dataset](https://github.com/olehmberg/winter/blob/ValueTypeDetection/winter-framework/testdata/ValueTypeDetection/triples.csv) and gathered [here](https://github.com/olehmberg/winter/blob/ValueTypeDetection/winter-framework/testdata/ValueTypeDetection/baseline.xlsx).
2. A baseline is created by manually transforming the data and using regex expressions to interpret the extracted values.
3. The choosen integer &date values are loaded and interpreted by the [TypeConverter](https://olehmberg.github.io/winter/javadoc/de/uni_mannheim/informatik/dws/winter/preprocessing/datatypes/TypeConverter.html)'s typeValue method.
4. The [TypeConverter](https://olehmberg.github.io/winter/javadoc/de/uni_mannheim/informatik/dws/winter/preprocessing/datatypes/TypeConverter.html)'s results were transfered back into the [baseline excel](https://github.com/olehmberg/winter/blob/ValueTypeDetection/winter-framework/testdata/ValueTypeDetection/baseline.xlsx) to obtain the following final test results. 

# Test results

## Integer
Total number of examples: 1000

Correctly parsed examples: 936

Accuracy: 0.936

## Date
Total number of examples: 49

Correctly parsed examples: 49

Accuracy: 1


An overview of all results can be found [here](https://github.com/olehmberg/winter/blob/ValueTypeDetection/winter-framework/testdata/ValueTypeDetection/baseline.xlsx).