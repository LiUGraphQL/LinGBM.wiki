This document describes the data used by the Linköping GraphQL Benchmark (LinGBM).

LinGBM is based on a scalable synthetic dataset that can be generated in an unlimited number of different sizes. Instead of designing a new dataset generator from scratch, LinGBM uses the dataset generator of the [Berlin SPARQL Benchmark (BSBM)][1]. However, for LinGBM it was necessary to develop a [slightly extended version of this dataset generator](https://github.com/LiUGraphQL/LinGBM/tree/master/tools/datasetgen).

The generated data can be created in the form of an SQL database or an RDF graph. While the RDF versions can be written in several RDF serialization formats, the SQL-database versions are written as an SQL dump file that can be imported by a MySQL server.

In the remainder of this document we provide i) an [Entity-Relationship diagram](#entity-relationship-diagram) that models the scenario captured by the benchmark datasets, ii) the corresponding [relational schema](#relational-schema) of the SQL-database version of the benchmark datasets, and iii) an [overview of the average cardinalities](#cardinalities-of-relationships) of the relationships in the generated data. For more details regarding the datasets and the dataset generator we refer to the [BSBM Dataset Specification](http://wifo5-03.informatik.uni-mannheim.de/bizer/berlinsparqlbenchmark/spec/Dataset/index.html).

## Entity-Relationship Diagram
The generated benchmark datasets capture a fictitious e-commerce scenario with products that have a type, a producer, and a number of different features. Moreover, for each product, there are offers by different vendors and reviews by different persons. Overall, the captured scenario consists of nine types of entities and eight types of relationships between such entities. The following Entity-Relationship diagram illustrates these entity types and relationship types.

![](https://raw.githubusercontent.com/wiki/LiUGraphQL/LinGBM/ERD.png)


## Relational Schema

The relational schema of the SQL-database version of the benchmark datasets consists of the following 10 relations/tables (where the underlined attributes belong to the primary key of the corresponding relation).

**Vendor** (<u>nr</u>, label, comment, homepage, country)<br/>
**Offer** (<u>nr</u>, <span style="border-bottom:1px dashed black;">product</span>, producer, <span style="border-bottom:1px dashed black;">vendor</span>, price, validFrom, validTo, deliveryDays, offerWebpage)<br/>
**Producer** (<u>nr</u>, label, comment, homepage, country)<br/>
**Product** (<u>nr</u>, label, comment, <span style="border-bottom:1px dashed black;">producer</span>, propertyNum1, propertyNum2, propertyNum3, propertyNum4, propertyNum5, propertyNum6, propertyTex1, propertyTex2, propertyTex3, propertyTex4, propertyTex5, propertyTex6)<br/>
**Person** (<u>nr</u>, name, mbox_sha1sum, country)<br/>
**Review** (<u>nr</u>, <span style="border-bottom:1px dashed black;">product</span>, producer, <span style="border-bottom:1px dashed black;">person</span>, reviewDate, title, text, language, rating1, rating2, rating3, rating4, publisher)<br/>
**ProductFeature** (<u>nr</u>, label, comment)<br/>
**ProductType** (<u>nr</u>, label, comment, parent)<br/>
**ProductTypeProduct** (<u>product</u>, <u>productType</u>)<br/>
**ProductFeatureProduct** (<u>product</u>, <u>productFeature</u>)

The following diagram provides a visual illustration of the relational schema, including the referential integrity constraints (foreign keys) between the tables.
![](https://raw.githubusercontent.com/wiki/LiUGraphQL/LinGBM/RM.png)

## Cardinalities of Relationships
The following table provides an overview of the average cardinalities of the relationships in the generated data. For more details, refer to the [rules for scaling and dataset population](http://wifo5-03.informatik.uni-mannheim.de/bizer/berlinsparqlbenchmark/spec/Dataset/index.html#datarules) of the BSBM Dataset Specification.

| Relationship | cardinalities |note|
| ------ | ------|------|
|Producer-Product|1: N| One producer per Product; 50 products on average per producer|
|Product-Review|1: N|10 reviews per product on average; 1 product per Review, selection follows a normal distribution|
|Product-Offer|1: N| 20 Offers on average per product; one Product per offer, selection follows a normal distribution|
|Person- Review|1: N|one author per Review; 20 reviews per person on average|
|Ratingsite-Review|1: N|Every Review belongs to one rating site; A rating site generated 10000 reviews on average|
|Vendors-Offers|1: N|one offer belongs to a vendor; 2000 offers on average per vendor|
|Product-ProductType|N:1|1 ProductType per product (leaves only)|
|Product-ProductFeature|M: N|10-20 ProductFeatures per product|


  [1]: http://wifo5-03.informatik.uni-mannheim.de/bizer/berlinsparqlbenchmark/
  [2]: http://wifo5-03.informatik.uni-mannheim.de/bizer/berlinsparqlbenchmark/spec/Dataset/index.html#triplenamedgraph
  [3]: http://wifo5-03.informatik.uni-mannheim.de/bizer/berlinsparqlbenchmark/spec/BenchmarkRules/index.html#datagenerator