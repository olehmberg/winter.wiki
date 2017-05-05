This page gives an overview of the different components of the WInte.r framework and introduces its overall architecture.

The WInte.r framework comprises a model and implementations for various data integration tasks. The general workflow of an end-to-end data integration process looks like the following.
-	Load the data into dataset objects
-	Apply schema matching to get correspondences between attributes
-	Apply identity resolution to get correspondences between records
-	Transform the data into a consolidated schema using the correspondences between the attributes
-	Use the correspondences between the records to perform data fusion and create one consolidated dataset

# Data Model
WInte.r does not require any specific data model for its operations. All methods implemented in the MatchingEngine expect objects implementing the Matchable interface, and the DataFusionEngine methods expect objects implementing the Fusable interface.
For a quick start, you can use the default model, which has pre-implemented readers of CSV and XML files. In general, records are loaded into a DataSet, which contains records and their schema, represented by attributes. Results of matching operations create objects of type Correspondence, which represents the connection between two records or attributes.
The matching operations are defined via blockers, matching rules, comparators and aggregators. The data fusion operations are defined via a data fusion strategy and conflict resolution functions.

# Matching
For schema matching and identity resolution, the MatchingEngine facade provides implementations for the following matching operations:

## Token-based Duplicate Detection / Identity Resolution
Finds duplicate records in a single data set (duplicate detection) or in two different data sets (identity resolution). Uses a Blocker to generate tokens from the records and a CorrespondenceAggregator to calculate a similarity value from the matching tokens.

## Rule-Based Duplicate Detection / Identity Resolution
Finds duplicate records in a single data set (duplicate detection) or in two different data sets (identity resolution). Accepts a MatchingRule and a Blocker as parameters. First, the Blocker is used to generate candidate pairs of records, which are then evaluated using the MatchingRule.

## Label-based Schema Matching
Finds similar attributes in two different data sets by applying a comparator to attribute names. A comparator specifies value pre-processing and a similarity measure to compare the values.

## Instance-based Schema Matching
Finds similar attributes in two different data sets by comparing the values of attributes. Uses a Blocker to generate tokens from the attribute values and a CorrespondenceAggregator to calculate a similarity value from the matching tokens.

## Duplicate-based Schema Matching
Finds similar attributes in two different data sets by comparing the values of duplicate records in both datasets. Accepts the correspondences between duplicate records, a SchemaMatchingRule and a SchemaBlocker as parameters. First, the SchemaBlocker is used to generate possible pairs of attributes. Then, the SchemaMatchingRule is applied to the values of all generated pairs for all duplicate records. Finally, the voting definition of the SchemaMatchingRule is used to aggregate the results to corespondences between attributes.

# Building Blocks for Matching
Internally, the MatchingEngine uses the algorithms from the de.uni_mannheim.informatik.wdi.matching.algorithms package. These algorithms are composed of different building blocks, which can be re-used for the implementation of further algorithms.
There are three types of building blocks: blockers, matching rules and aggregators:

**Blocker**: A blocker transforms one or multiple datasets into pairs of records. The main objective is to reduce the number of comparisons that have to be performed in the subsequent steps while still keeping the pairs that are actual matches. The blockers can receive correspondences as additional input. These can be used to perform the blocking and/or can be added to the generated pairs to be used by the following matcher.

**MatchingRule**: A matching rule is applied to a pair of records and determines if they are a match or not. A pair can contain additional correspondences that can be used by the matching rule to make its decision. There are two different types of matching rules:

**Filtering Matching Rule**: receives a pair of records and possibly many correspondences from the blocker and decides if this pair is a match, in which case it is produced as correspondence. Non-matching pairs are filtered out.

**Aggregable Matching Rule**: receives a pair of records and one of the correspondences from the blocker and decides if this pair is a match, in which case it is produced as correspondence. If multiple correspondences exist for a pair, it can create multiple output correspondences (which act as votes). The rule also specifies how such correspondences should be grouped for aggregation by an Aggregator.

**Aggregator**: An aggregator combines multiple correspondences by aggregating their similarity scores. Such aggregations can be sum, average, voting or top-k.

These building blocks can be combined into two basic matcher architectures:

(1)	Rule-based Matching
![Rule-based Matching](/img/rule_based_matching.png)

(2)	Voting-based Matching
![Voting-based Matching](/img/voting_based_matching.png)

## Implemented Blockers:
**Standard Blocker**: Uses a blocking key generator to define record pairs. One or multiple blocking keys are generated for each record. All records with the same blocking key form a “block”. All possible pairs of records from the same block are created as result.

**Sorted Neighbourhood Method**: The records are sorted by their blocking key. Then, a sliding window is applied to the data and each record is paired with its neighbours.

## Implemented Matching Rules:
**LinearCombinationMatchingRule (FilteringMatchingRule)**: Applies a pre-defined set of comparators to the pair of records and calculates a linear combination of their scores as similarity value.

**VotingMatchingRule (AggregatableMatchingRule)**: Creates a correspondence for each causal correspondence provided by the blocker. In duplicate-based schema matching, the blocker creates the duplicates as causes for the attribute pairs and the voting rule then casts a vote for each duplicate.

## Implemented Aggregators:
**CorrespondenceAggregator**: Aggregates the scores of correspondences in the same group. Possible Configurations: Sum, Count, Average, Voting

**TopKAggregator**: Filters out all but the k correspondences with the highest similarity per group.

# Data Fusion
The data fusion method expects datasets in a consolidated schema and correspondences between their records. From these correspondences, groups of records which represent the same entity are collected for each attribute. Such an entity/attribute group then contains all values for this combination from the input datasets. To decide for a final value, a ConflictResolutionFunction is applied to the values.

WInte.r provides a DataFusionEngine, which handles the fusion process. The DataFusionEngine is initialised with a DataFusionStrategy. This strategy defines a ConflictResolutionFunction and an EvaluationRule for each attribute. These functions determine how a final value is chosen from multiple possible values and how it is evaluated.

## Implemented Conflict Resolution Functions

- Voting: Applies majority voting to the values
- ClusteredVote: Clusters all values using the provided similarity measure and returns the centroid of the largest resulting cluster
- Intersection: Creates the intersection of all values (applicable if values are sets)
IntersectionKSources: Creates a set of all values that are included in at least k input values (applicable if values are sets)
- Union: Creates the union of all values (applicable if values are sets)
- FavourSources: Returns the value from the source with the highest score (as defined by the user)
- MostRecent: Returns the value from the source that is most recent (as defined by the user)
- Average: Returns the average of all values (numeric)
- Median: Returns the median of all values (numeric)
- LongestString: Returns the longest value by character count (strings)
-  ShortestString: Returns the shortest value by character count (strings)
