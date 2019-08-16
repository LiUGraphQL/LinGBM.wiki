#### Table of Contents
* [Overview of Choke Point Coverage by the Query Templates](#overview-of-choke-point-coverage-by-the-query-templates)
* [QT1](#qt1)
* [QT2](#qt2)
* [QT3](#qt3)
* [QT4](#qt4)
* [QT5](#qt5)
* [QT6](#qt6)
* [QT7](#qt7)
* [QT8](#qt8)
* [QT9](#qt9)
* [QT10](#qt10)
* [QT11](#qt11)
* [QT12](#qt12)
* [QT13](#qt13)
* [QT14](#qt14)
* [QT15](#qt15)
* [QT16](#qt16)
***

## Overview of Choke Point Coverage by the Query Templates
|           |[1.1][1]|[2.1][2]|[2.2][3]|[2.3][4]|[2.4][5]|[2.5][6]|[3.1][7]|[3.2][8]|[3.3][9]|[4.1][10]|[4.2][11]|[4.3][12]|[4.4][13]|[4.5][14]|[5.1][15]|[5.2][16]|
|------     |:------:|:------:|:------:|:------:|:------:|:------:|:------:|:------:|:------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|
|[QT1](#qt1)| X      | x      | x      |        |        |        |        |        |        |         |         |         |         |         |         |         |
|[QT2](#qt2)|       | X      |       |        |        |        |        |        |        |         |         |         |         |         |         |         |
|[QT3](#qt3)| X     |       |  X     | X       |        |        |        |        |        |         |         |         |         |         |         |         |
|[QT4](#qt4)|       |       |  X     | X      |        | x       |        |        |        |         |         |         |         |         |         |         |
|[QT5](#qt5)|       | x      | x      |  X      |  X      |        |        |        |        |         |         |         |         |         |         |         |
|[QT6](#qt6)|       | x      | X     |        |        |  X      |        |        |        |         |         |         |         |         |         |         |
|[QT7](#qt7)| X      |       |       | X     |        | x       |        | X       |        |         |         |         |         |         |         |         |
|[QT8](#qt8)| X      |       |       |        |        |        | X       |        | X       |         |         |         |         |         |         |         |
|[QT9](#qt9)| X      | x     | x      |        |        | X       | X       |        | X       |         |         |         |         |         |         |         |
|[QT10](#qt10)|X       |       |       |        |        |        |        |        |        | X        |         |         |         |         |         |         |
|[QT11](#qt11)| X      |       |       |        |        | X       |        |        |        |         |         |         | X        |         |         |         |
|[QT12](#qt12)|X       |X       |       |        |        |        |        |        |        |         |         |X         |         |         |         |         |
|[QT13](#qt13)|X       |X       |       |        |        |        |        |        |        |         |X        | X        |         |         |         |         |
|[QT14](#qt14)|X       |X       |       |        |        |        |        |        |        |X         |X         |X         |         |X         |         |         |
|[QT15](#qt15)|       |       |       |        |        |        |        |        |        |         |         |         |         |         |         |X         |
|[QT16](#qt16)|       |       |       |        |        |        |        |        |        |         |         |         |         |         |X         |         |

[1]: Choke-Points-for-a-GraphQL-Performance-Benchmark#cp-1-1

[2]: Choke-Points-for-a-GraphQL-Performance-Benchmark#cp-2-1
[3]: Choke-Points-for-a-GraphQL-Performance-Benchmark#cp-2-2
[4]: Choke-Points-for-a-GraphQL-Performance-Benchmark#cp-2-3
[5]: Choke-Points-for-a-GraphQL-Performance-Benchmark#cp-2-4
[6]: Choke-Points-for-a-GraphQL-Performance-Benchmark#cp-2-5

[7]: Choke-Points-for-a-GraphQL-Performance-Benchmark#cp-3-1
[8]: Choke-Points-for-a-GraphQL-Performance-Benchmark#cp-3-2
[9]: Choke-Points-for-a-GraphQL-Performance-Benchmark#cp-3-3

[10]: Choke-Points-for-a-GraphQL-Performance-Benchmark#cp-4-1
[11]: Choke-Points-for-a-GraphQL-Performance-Benchmark#cp-4-2
[12]: Choke-Points-for-a-GraphQL-Performance-Benchmark#cp-4-3
[13]: Choke-Points-for-a-GraphQL-Performance-Benchmark#cp-4-4
[14]: Choke-Points-for-a-GraphQL-Performance-Benchmark#cp-4-5

[15]: Choke-Points-for-a-GraphQL-Performance-Benchmark#cp-5-1
[16]: Choke-Points-for-a-GraphQL-Performance-Benchmark#cp-5-2

***

## QT1

**Template file:** [./artifacts/queryTemplates/main/QT1.txt](https://github.com/LiUGraphQL/LinGBM/blob/master/artifacts/queryTemplates/main/QT1.txt)

**Description:** <br/>
Queries of this template retrieve several attributes of every review about a product in a given offer.

While every offer is about a single product, from products to reviews we have a *1: N* relationship where the average out-degree is 10 (i.e., on average every product has 10 reviews). Hence, the result tree of each query of this template has about 10 leaf nodes that are all different from one another.

By requesting several attributes of the leaf nodes of the result (i.e., the reviews) this query template covers chokepoint CP 1.1. Additionally, to a lesser degree, the template also covers CP 2.2 (because of the traversal from an offer to its product) and CP 2.1 (because of the traversal from the product to its reviews).

**Choke points covered by this template:** 
* [CP 1.1: Multi-attribute retrieval](Choke-Points-for-a-GraphQL-Performance-Benchmark#cp-11-multi-attribute-retrieval)<br/>
* ( [CP 2.1 Traversal of different 1:N relationship types](Choke-Points-for-a-GraphQL-Performance-Benchmark#cp-21-traversal-of-different-1n-relationship-types) )  (only one 1:N, not multiple different ones)<br/>
* ( [CP 2.2: Efficient traversal of 1:1 relationship types](Choke-Points-for-a-GraphQL-Performance-Benchmark#cp-22-efficient-traversal-of-11-relationship-types) )  (only one N:1, not multiple different ones)<br/>

**Placeholder:** *$offerID*<br/>
**Placeholder type:**: ID<br/>
**Placeholder meaning:**: the *nr* attribute of some offers<br/>
**Possible values of the placeholder:** All the offer IDs in the specific benchmark dataset can be used for this query template.<br/>
**Number of possible instances:** For a scale factor of *N*, we can generate *20\*N* instances of this query template, because per 1000 products, there are 20000 offers generated.<br/>

## QT2. 

**Template file:** [./artifacts/queryTemplates/main/QT2.txt](https://github.com/LiUGraphQL/LinGBM/blob/master/artifacts/queryTemplates/main/QT2.txt)

**Description:**<br/>
Queries of this template retrieve all the reviews about all the products of a given producer.

Hence, these queries traverse along a sequence of two 1: N relationships. The first one (from the given producer to its products) has an average out-degree of 50, and the second one (from the products to the reviews) has an average out-degree of 10. Consequently, the result tree of such a query has about 500 leaf nodes that are all different from one another.

Due to the traversal along a sequence of 1: N relationships, this template covers chokepoint CP 2.1.<br/>

**Choke points covered by this template:**
* [CP 2.1 (Traversal of different 1: N relationship types)](Choke-Points-for-a-GraphQL-Performance-Benchmark#cp-21-traversal-of-different-1n-relationship-types)<br/>

**Placeholder:** *$producerID*<br/>
**Placeholder type:** ID<br/>
**Placeholder meaning:** the *nr* attribute of some producer<br/>
**Possible values for the placeholder:** All the producer IDs in the specific benchmark dataset can be used for this query template.<br/>
**Number of possible instances:** For a scale factor of *N*, we can generate *N/50* instances of this query template, because per 1000 products, there are 22 producers generated.<br/>

## QT3

**Template file:** [./artifacts/queryTemplates/main/QT3.txt](https://github.com/LiUGraphQL/LinGBM/blob/master/artifacts/queryTemplates/main/QT3.txt)

**Description:** <br/>
Queries of this template retrieve several attributes of both the product type and its parent type for a product discussed by a given review.

These queries traverse along a sequence of three N:1 relationships, because every review is about one product, and every product has one product type which, in turn, has one parent type. Hence, given a review, there is only one corresponding parent type in the dataset. Consequently, the result tree of such a query has only a single leaf node.

Due to the traversal along a sequence of N:1 relationships, queries of this template cover chokepoint CP 2.2. By requesting several attributes of some internal nodes of the result tree (namely, the product type nodes) these queries cover chokepoints CP 2.3 and CP 1.1. Additionally, CP 1.1 is covered again by requesting multiple attributes of the leaf node (the parent type).<br/>

**Choke points covered by this template:**
* [CP 1.1 Multi-attribute retrieval](Choke-Points-for-a-GraphQL-Performance-Benchmark#cp-11-multi-attribute-retrieval)<br/>
* [CP 2.2 Traversal of different 1:1 relationship types](Choke-Points-for-a-GraphQL-Performance-Benchmark#cp-22-efficient-traversal-of-11-relationship-types)<br/>
* [CP 2.3: Relationship traversal with and without retrieval of intermediate object data](Choke-Points-for-a-GraphQL-Performance-Benchmark#cp-23-relationship-traversal-with-and-without-retrieval-of-intermediate-object-data)<br/>

**Placeholder:** *$reviewID*<br/>
**Placeholder type:** ID<br/>
**Placeholder meaning:** the *nr* attribute of some review<br/>
**Possible values for the placeholder:** All the review IDs in the specific benchmark dataset can be used for this query template.<br/>
**Number of possible instances:** For a scale factor of *N*, we can generate *10\*N* instances of this query template, because per 1000 products, there are 10,000 reviews generated.<br/>

## QT4

**Template file:** [./artifacts/queryTemplates/main/QT4.txt](https://github.com/LiUGraphQL/LinGBM/blob/master/artifacts/queryTemplates/main/QT4.txt)

**Description:** 
Queries of this template retrieve details of the reviews about the products in a given offer, including the country code of the reviewer’s country.

While every offer is about a single product, from products to reviews we have a 1: N relationship where the average out-degree is 10 (i.e., on average every product has 10 reviews). Furthermore, every review has a single reviewer, and every reviewer has a single country. However, different reviews may have the same reviewer and different reviewers may have the same country. Hence, the result tree of each query of this template has about 10 leaf nodes where some of them may be duplicates of one another. Similarly, intermediate nodes 
 
By requesting several attributes of the intermediate object (i.e., the product or reviews), this query template covers chokepoint CP 2.3. Additionally, the template also covers CP 2.2 (because of the traversal from an offer to its product, from a review to its reviewer and then to the reviewer’s country) and, to a lesser degree, CP 2.5 (because different reviews may have the same reviewer and different reviewers may have the same country).

**Choke points covered by this template:**
* [CP 2.2: Traversal of different 1:1 relationship types](Choke-Points-for-a-GraphQL-Performance-Benchmark#cp-22-efficient-traversal-of-11-relationship-types)<br/>
* [CP 2.3: Relationship traversal with and without retrieval of intermediate object data](Choke-Points-for-a-GraphQL-Performance-Benchmark#cp-23-relationship-traversal-with-and-without-retrieval-of-intermediate-object-data)<br/>
* ( [CP 2.5: Acyclic relationship traversal that visits data objects repeatedly](Choke-Points-for-a-GraphQL-Performance-Benchmark#cp-25-acyclic-relationship-traversal-that-visits-data-objects-repeatedly) )  (only to obtain the country code in the end)<br/>

**Placeholder:** *$offerID*<br/>
**Placeholder type:** ID<br/>
**Placeholder meaning:** the *nr* attribute of some product<br/>
**Possible values of the placeholder:** All the offer IDs in the specific benchmark dataset can be used for this query template.<br/>
**Number of possible instances:** For a scale factor of *N*, we can generate *20\*N* instances of this query template, because per 1000 products, there are 20,000 offers generated.<br/>


## QT5

**Template file:** [./artifacts/queryTemplates/main/QT5.txt](https://github.com/LiUGraphQL/LinGBM/blob/master/artifacts/queryTemplates/main/QT5.txt)

**Description:**<br/>
Queries of this template go from a given product to its reviews and back, repeatedly for four times, and request the review titles along the way and the product label in the end. 
 
Hence, these queries alternate between traversing along a 1: N relationship and traversing back along the inverse of that relationship. The 1:N relationship (from a product to its reviews) has an average out-degree of 10 (i.e., on average every product has 10 reviews) and, in the opposite direction, every review is for a single product. Hence, each query of this template repeatedly visits the same product and the same ca. 10 reviews. Thus, the query result trees consist of ca. 10,000 leaf nodes that all represent the same product, and the trees contain many duplicate internal nodes (not only within each level of depth but also across levels).
 
While queries of this template may not seem to be queries that may be used in practice, they are a typical example of queries the traverse relationships in cycles, coming back to the same nodes multiple times. Hence, this query template covers chokepoint CP 2.4. Additionally, this query template covers chokepoint CP 2.3 because the queries request attributes of the internal nodes of the result tree (i.e., the review titles).
 
**Choke points covered by this template:**
* ( [CP 2.1: Traversal of different 1: N relationship types](Choke-Points-for-a-GraphQL-Performance-Benchmark#cp-21-traversal-of-different-1n-relationship-types) )  (only one 1: N, not multiple different ones)<br/>
* ( [CP 2.2: Traversal of different 1:1 relationship types](Choke-Points-for-a-GraphQL-Performance-Benchmark#cp-22-efficient-traversal-of-11-relationship-types) )  (only one N:1, not multiple different ones)<br/>
* [CP 2.3: Relationship traversal with and without retrieval of intermediate object data](Choke-Points-for-a-GraphQL-Performance-Benchmark#cp-23-relationship-traversal-with-and-without-retrieval-of-intermediate-object-data)<br/>
* [CP 2.4: Traversal of relationships that form cycles](Choke-Points-for-a-GraphQL-Performance-Benchmark#cp-24-traversal-of-relationships-that-form-cycles)<br/>

**Placeholder:** *$productID*<br/>
**Placeholder type:** ID<br/>
**Placeholder meaning:** the *nr* attribute of some product<br/>
**Possible values for the placeholder:** All the product IDs in the specific benchmark dataset can be used for this query template.<br/>
**Number of possible instances:** For a scale factor of *N*, we can generate *N* instances of this query template, because the BSBM data generator is scaled by the number of products.<br/>

## QT6

**Template file:** [./artifacts/queryTemplates/main/QT6.txt](https://github.com/LiUGraphQL/LinGBM/blob/master/artifacts/queryTemplates/main/QT6.txt)

**Description:**<br/>
Queries of this template retrieve the country of the producers that produce the products offered by a given vendor.
 
Queries of this template traverse along a sequence of one 1: N relationship and three N:1 relationships. That is, from a vendor to its offers we have a 1: N relationship, which has an average out-degree of 2000. Thereafter, every offer is about a single product, every product has a single producer, and every product is from a single country. Hence, the result trees of these queries have about 2000 leaf nodes. However, vendors may have multiple different offers about the same product, several of these products may be from the same producer, and different producers may be from the same country. Hence, there may be duplicates among the leaf nodes as well as among the internal nodes of the result trees.
 
Due to the latter property, this template presents a typical example of queries that do not traverse in cycles and yet visit nodes multiple times. Hence, the template covers chokepoint CP 2.5. Additionally, the template covers CP 2.2 because of the sequence of N:1 relationships that the queries traverse (i.e., from an offer to its product, from the product to its producer, and from the producer to its country).

**Choke points covered by this template:**
* ( [CP 2.1: Traversal of different 1: N relationship types](Choke-Points-for-a-GraphQL-Performance-Benchmark#cp-21-traversal-of-different-1n-relationship-types) )  (only one 1: N, not multiple different ones)<br/>
* [CP 2.2: Traversal of different 1:1 relationship types](Choke-Points-for-a-GraphQL-Performance-Benchmark#cp-22-efficient-traversal-of-11-relationship-types)<br/>
* [CP 2.5: Acyclic relationship traversal that visits data objects repeatedly](Choke-Points-for-a-GraphQL-Performance-Benchmark#cp-25-acyclic-relationship-traversal-that-visits-data-objects-repeatedly)<br/>

**Placeholder:** *$vendorID*<br/>
**Placeholder type:** ID<br/>
**Placeholder meaning:** the *nr* attribute of some vendor<br/>
**Possible values for the placeholder:** All the vendor IDs in the specific benchmark dataset can be used for this query template.<br/>
**Number of possible instances:** For a scale factor of *N*, we can generate *N/100* instances of this query template, because per 1000 products, there are 12 vendors generated.<br/>


## QT7

**Template file:** [./artifacts/queryTemplates/main/QT7.txt](https://github.com/LiUGraphQL/LinGBM/blob/master/artifacts/queryTemplates/main/QT7.txt)

**Description:**<br/>
Queries of this template retrieve data about 10 offers of a given vendor where these offers must be the first 10 at a given offset within the list of all offers of the given vendor.
 
From a vendor to its offers we have a 1: N relationship with an average out-degree of 2000 (i.e., on average, every vendor has 2000 offers). In addition, every offer is about a single product, but different offers may be about the same product. Hence, the result tree of each query of this template has about 10 leaf nodes that may be duplicates of one another.

The chokepoint covered primarily by this template is CP 3.2. Additionally, the template covers chokepoints CP 1.1 (because the queries request multiple attributes of the products), CP 2.3 (because the queries request an attribute of internal result tree nodes, i.e., the offers) and, to a lesser degree, CP 2.5 (because different offers may be about the same product; however, chances are small that some of the selected 10 offers are about the same product).

**Choke points covered by this template:**
* [CP 1.1: Multi-attribute retrieval](Choke-Points-for-a-GraphQL-Performance-Benchmark#cp-11-multi-attribute-retrieval)<br/>
* [CP 2.3: Relationship traversal with and without retrieval of intermediate object data](Choke-Points-for-a-GraphQL-Performance-Benchmark#cp-23-relationship-traversal-with-and-without-retrieval-of-intermediate-object-data)<br/>
* ( [CP 2.5: Acyclic relationship traversal that visits data objects repeatedly](Choke-Points-for-a-GraphQL-Performance-Benchmark#cp-25-acyclic-relationship-traversal-that-visits-data-objects-repeatedly) )  (only to obtain the product label in the end; chances are little that we end up at the same product multiple times)<br/>
* [CP 3.2: Paging with offset](Choke-Points-for-a-GraphQL-Performance-Benchmark#cp-32-paging-with-offset)<br/>

**Placeholders:** *$vendorID, $offset* <br/>
**Placeholder types:** ID, Int <br/>
**Placeholder meaning:** *$vendorID* is the nr attribute of some vendor, and *$offset* specifies the offset <br/>
**Possible values for the placeholders:** All the vendor IDs in the specific benchmark dataset can be used for *$vendorID*;  the value of *$offset* can be selected from the interval [1,200].<br/>
**Number of possible instances:** For a scale factor of *N*, we can generate about *20\*N (i.e., (N/100)\*2000)* instances of this query template, because per 1000 products, there are 12 vendors generated. In addition, the number of possible values for $offset is about 2000 because, on average, every vendor has 2000 offers. <br/>

## QT8

**Template file:** [./artifacts/queryTemplates/main/QT8.txt](https://github.com/LiUGraphQL/LinGBM/blob/master/artifacts/queryTemplates/main/QT8.txt)

**Description:**<br/>
Queries of this template retrieve data about a given number of offers that are the first in the list of all offers sorted by a given ordering criterion. 
 
The result tree of each query of this template has 10 different leaf nodes.
 
The main purpose of this query template is to cover chokepoints CP 3.1 and CP 3.3. Additionally, it also covers chokepoint CP 1.1.

**Choke points covered by this template:** 
* [CP 1.1: Multi-attribute retrieval](Choke-Points-for-a-GraphQL-Performance-Benchmark#cp-11-multi-attribute-retrieval)<br/>
* [CP 3.1: Paging without offset](Choke-Points-for-a-GraphQL-Performance-Benchmark#cp-31-paging-without-offset)<br/>
* [CP 3.3: Ordering](Choke-Points-for-a-GraphQL-Performance-Benchmark#cp-33-ordering)<br/>

**Placeholders:** *$cnt, $attrOffer1, $attrOffer2* <br/>
**Placeholder types:** Int, OffersSortingField, OffersSortingField <br/>
**Placeholder meaning:** *$cnt* is the number of offers to be retrieved, *$attrOffer1* specifies the main sort order, and *$attrOffer2* specifies the secondary sort order <br/>
**Possible values for the placeholders:** The value of *$cnt* can be selected from the interval [200, 300];  the value of *$attrOffer1* can be any of the 10 values of OffersSortingField, and the same holds for *$attrOffer2*.<br/>
**Number of possible instances:** We can generate *10,000 (i.e.100\*10\*9)* instances of this query template, because the number of value for *$attr1* and for *$attr2* is 10, respectively, and there are 100 possible values for $cnt.<br/>

## QT9

**Template file:** [./artifacts/queryTemplates/main/QT9.txt](https://github.com/LiUGraphQL/LinGBM/blob/master/artifacts/queryTemplates/main/QT9.txt)

**Description:**<br/>
Queries of this template retrieve data about the reviews for the products in the first 50 offers by a given vendor. For each such product, the reviews have to be sorted on a given field. Hence, in contrast to the previous query template, which is about sorting a whole set of things (offers in this specific case), this query template requires sorting in separate subsets (namely, sets of reviews).

Queries of this template traverse along a sequence of a 1: N relationship (from a vendor to its offers), an N:1 relationships (the offers to their products). and another 1: N relationship (from products to their reviews).
That is, from a vendor to its offers we have a 1: N relationship, which has an average out-degree of 2000.

From vendor to offers we have a 1: N relationship where the average out-degree is 2000 (i.e., on average every vendor has 2000 offers). In addition, every offer is about a single product, there would be 2000 product (with same products multiple times), and every product has 10 reviews on average. Hence, the result tree of each query of this template has about 20000 leaf nodes that some reviews may repeat multiple times.

By requesting several attributes of the leaf nodes of the result (i.e., the reviews) this query template covers chokepoint CP 1.1. Additionally, this query template covers chokepoint CP 3.1 (because of adding paging without offset on offers) and chokepoint CP 3.3 (because of adding ordering on the leaf nodes of the result (i.e., the reviews))

**Choke points covered by this template:**
* [CP 1.1: Multi-attribute retrieval](Choke-Points-for-a-GraphQL-Performance-Benchmark#cp-11-multi-attribute-retrieval)<br/>
* ( [CP2.1: Traversal of different 1: N relationship types](Choke-Points-for-a-GraphQL-Performance-Benchmark#cp-21-traversal-of-different-1n-relationship-types) )  (only one 1:N, not multiple different ones)<br/>
* ( [CP 2.2: Traversal of different 1:1 relationship types](Choke-Points-for-a-GraphQL-Performance-Benchmark#cp-22-efficient-traversal-of-11-relationship-types) )  (only one N:1, not multiple different ones)<br/>
* [CP 2.5: Acyclic relationship traversal that visits data objects repeatedly](Choke-Points-for-a-GraphQL-Performance-Benchmark#cp-25-acyclic-relationship-traversal-that-visits-data-objects-repeatedly)<br/>
* [CP 3.1: Paging without offset](Choke-Points-for-a-GraphQL-Performance-Benchmark#cp-31-paging-without-offset)<br/>
* [CP 3.3: Ordering](Choke-Points-for-a-GraphQL-Performance-Benchmark#cp-33-ordering)<br/>

**Placeholders:** *$vendorID, $attrReview* <br/>
**Placeholder types:** ID, ReviewFieldInput <br/>
**Placeholder meaning:** *$vendorID* is the nr attribute of some vendor, and, *$attrReview* specifies the field of reviews to be used for sorting <br/>
**Possible values for the placeholders:** All vendor IDs in the specific benchmark dataset can be used for *$vendorID*; the value for *$attrReview* can be any of the 9 values of ReviewField.<br/>
**Number of possible instances:** For a scale factor of *N*, we can generate *(N/100)\*9* instances of this query template, because per 1000 products, there are 12 vendors generated. And the number of possible values for *$attrReview* is 9.<br/>


## QT10

**Template file:** [./artifacts/queryTemplates/main/QT10.txt](https://github.com/LiUGraphQL/LinGBM/blob/master/artifacts/queryTemplates/main/QT10.txt)

**Description:**<br/>
Queries of this template retrieve all reviews with text that contains the given string.
 
Review texts of different reviews may contain common substrings. Hence, the result of each query of this template consists of a number of different reviews, where this number depends on the selected search string. In general, this number may range from zero (none of the reviews contains the given search string) to the number of all reviews in the benchmark dataset (which is 10x the scale factor).
 
Primarily, this query template covers chokepoint CP 4.1. Additionally, by requesting several attributes of the leaf nodes of the resulting reviews, this query template also covers chokepoint CP 1.1.
 
**Choke points covered by this template:**
* [CP 1.1 Multi-attribute retrieval](Choke-Points-for-a-GraphQL-Performance-Benchmark#cp-11-multi-attribute-retrieval)<br/>
* [CP 4.1 String matching](Choke-Points-for-a-GraphQL-Performance-Benchmark#cp-41-string-matching)<br/>

**Placeholder:** *$textOfReviewKeyword*<br/>
**Placeholder type:** String <br/>
**Placeholder meaning:** the target string which is contained in the text of reviews<br/>
**Possible values for the placeholder:** The value of *$textOfReviewKeyword* can be any word from dictionary 2 in BSBM (around 90,000 words totally)<br/>
**Number of possible instances:** We can generate around *90,000* instances of this query template, because the text of review is a string with 50-200 terms, which is generated from 90,000 words.<br/>

## QT11

**Template file:** [./artifacts/queryTemplates/main/QT11.txt](https://github.com/LiUGraphQL/LinGBM/blob/master/artifacts/queryTemplates/main/QT11.txt)

**Description:**<br/>
Queries of this template search for all offers of a given vendor by using a search condition (instead of starting the traversal from the given vendor as done in Q6). Then, for each offer, the price and the offerWebpage is requested, as well as data about the offered product.

From a vendor to its offers we have a 1:N relationship, which has an average out-degree of 2000. Thereafter, every offer is about a single product. Hence, the result trees of these queries have about 2000 leaf nodes. However, vendors may have multiple different offers about the same product. Hence, there may be duplicates among the leaf nodes as well as among the internal nodes of the result trees.

Due to the latter property, this template is another example of queries that do not traverse in cycles and yet visit nodes multiple times. Hence, the template covers chokepoint CP 2.5. Besides this property, the primary focus of this query is chokepoint CP 4.4 (Subquery-based search). Additionally, by requesting several attributes of the requested objects, this template also covers chokepoint CP 1.1.
 
**Choke points covered by this template:**
* [CP 1.1 Multi-attribute retrieval](Choke-Points-for-a-GraphQL-Performance-Benchmark#cp-11-multi-attribute-retrieval)<br/>
* [CP 2.5 Acyclic relationship traversal that visits data objects repeatedly](Choke-Points-for-a-GraphQL-Performance-Benchmark#cp-25-acyclic-relationship-traversal-that-visits-data-objects-repeatedly)<br/>
* [CP 4.4 Subquery-based search](Choke-Points-for-a-GraphQL-Performance-Benchmark#cp-44-subquery-based-search)<br/>

**Placeholder:** *$vendorID*<br/>
**Placeholder type:** ID <br/>
**Placeholder meaning:** *$vendorID* is the nr attribute of some vendors<br/>
**Possible values for the placeholder:** All vendor IDs in the specific benchmark dataset can be used for this template.<br/>
**Number of possible instances:** For a scale factor of *N*, we can generate *N/100* instances of this query template, because per 1000 products, there are 12 vendors generated.<br/>

## QT12

**Template file:** [./artifacts/queryTemplates/main/QT12.txt](https://github.com/LiUGraphQL/LinGBM/blob/master/artifacts/queryTemplates/main/QT12.txt)

**Description:**<br/>
Queries of this template retrieve data about offers for products of a given producer. These offers are filtered based on a given vendor ID. The filter condition in this query template is the same as the search condition in the previous template.
 
These queries traverse along two 1:N relationships. The first one (from the given producer to its products) has an average out-degree of 50, and the second one (from the products to the offers) has an average out-degree of 20. Consequently, there are about 1000 offers totally for a given producer. By filtering the retrieved offers based on the subquery with the vendor ID, the number of leaf nodes of the result tree may thus range from 0 to about 1000.
 
Primarily, this query template covers chokepoint CP 4.3 (because it uses a subquery to filter the retrieved offers). Additionally, by requesting several attributes of the offers and of the offered products, this query template covers chokepoint CP 1.1. Moreover, by traversing along two 1:N relationships, this query template covers CP 2.1.

**Choke points covered by this template:**
* [CP 1.1 Multi-attribute retrieval](Choke-Points-for-a-GraphQL-Performance-Benchmark#cp-11-multi-attribute-retrieval)<br/>
* [CP 2.1 Traversal of different 1:N relationship types](Choke-Points-for-a-GraphQL-Performance-Benchmark#cp-21-traversal-of-different-1n-relationship-types)<br/>
* [CP 4.3 Subquery-based filtering](Choke-Points-for-a-GraphQL-Performance-Benchmark#cp-43-subquery-based-filtering)<br/>

**Placeholders:** *$producer, $vendor*<br/>
**Placeholder types:** ID, ID <br/>
**Placeholder meaning:** *$producerID* is the nr attribute of some producer, and *$vendorID* is the nr attribute of some vendor<br/>
**Possible values for the placeholders:** All producer IDs in the specific benchmark dataset can be used for *$producerID*, and all vendor IDs in the dataset can be used for *$vendorID*.<br/>
**Number of possible instances:** For a scale factor of *N*, we can generate *(N/50)\*(N/100)* instances of this query template, because per 1000 products, there are 22 producers and 12 vendors generated.

## QT13

**Template file:** [./artifacts/queryTemplates/main/QT13.txt](https://github.com/LiUGraphQL/LinGBM/blob/master/artifacts/queryTemplates/main/QT13.txt)

**Description:**<br/>
Queries of this template retrieve data about offers for products of a given producer. These offers are filtered based on a date associated with the vendors of the offers. By using a date range test, the filter condition in this query template is more complex than the one in the previous template.
 
The characteristics of query results for this template are the same as for the previous template.

Primarily, this query template covers chokepoints CP 4.3 (because it uses a subquery to filter the retrieved offers) and CP 4.2 (because the filter condition considers dates). Additionally, for the same reasons as for the previous template, this template also covers chokepoints CP 1.1 and CP 2.1. 

**Choke points covered by this template:**
* [CP 1.1 Multi-attribute retrieval](Choke-Points-for-a-GraphQL-Performance-Benchmark#cp-11-multi-attribute-retrieval)<br/>
* [CP 2.1 Traversal of different 1:N relationship types](Choke-Points-for-a-GraphQL-Performance-Benchmark#cp-21-traversal-of-different-1n-relationship-types)<br/>
* [CP 4.2 Date matching](Choke-Points-for-a-GraphQL-Performance-Benchmark#cp-42-date-matching)<br/>
* [CP 4.3 Subquery-based filtering](Choke-Points-for-a-GraphQL-Performance-Benchmark#cp-43-subquery-based-filtering)<br/>

**Placeholders:** *$producerID, $date*<br/>
**Placeholder types:** ID, Date<br/>
**Placeholder meaning:**  *$producerID* is the nr attributes of some producers, and *$date* specifies a date<br/>
**Possible values for the placeholders:** All producer IDs in the specific benchmark dataset can be used for *$producerID*; the value of *$date* can be any date from 2000-09-20 to 2006-12-23.<br/>
**Number of possible instances:** For a scale factor of *N*, we can generate *(N/50)\*2285* instances of this query template, because per 1000 products, there are 22 producers generated. In addition, the number of possible values for *$date* is 2285 (because the publishDate value of each vendor is a date in the range from 2000-09-20 to 2006-12-23).<br/>

## QT14

**Template file:** [./artifacts/queryTemplates/main/QT14.txt](https://github.com/LiUGraphQL/LinGBM/blob/master/artifacts/queryTemplates/main/QT14.txt)

**Description:**<br/>
Queries of this template retrieve products that produced by a given producer and then retrieve offers that offer these products. Then the queries filter these offers by conjunctions of multiple conditions in a subquery. Lastly, queries retrieve price and offerWebpage of these offers and further retrieve product of these offers.
 
These queries traverse along two 1: N relationships. The first one (from the given producer to its products) has an average out-degree of 50, and the second one (from the products to the offers) has an average out-degree of 20. Consequently, there are about 1000 offers totally for a given producer. Because the retrieved offers are filtered by a subquery with conjunctions of multiple conditions,  the number of leaf nodes of the result tree is between 1 to 1000, which may be the same from one another.

By requesting several attributes of the leaf nodes of the result (i.e., the reviews) this query template covers chokepoint CP 1.1. This query template covers CP 2.1 because of traversing along two 1: N relationships. Additionally, the template also covers CP 4.1, CP 4.2, CP 4.3 and CP 4.5 (because of using a conjunction of multiple conditions as a subquery to filter the retrieved result, and containing string matching and date range matching in the conditions).
 
**Choke points covered by this template:**
* [CP 1.1 Multi-attribute retrieval](Choke-Points-for-a-GraphQL-Performance-Benchmark#cp-41-string-matching)<br/>
* [CP 2.1 Traversal of different 1: N relationship types](Choke-Points-for-a-GraphQL-Performance-Benchmark#cp-21-traversal-of-different-1n-relationship-types)<br/>
* [CP 4.1 String matching](Choke-Points-for-a-GraphQL-Performance-Benchmark#cp-41-string-matching)<br/>
* [CP 4.2 Date matching](Choke-Points-for-a-GraphQL-Performance-Benchmark#cp-42-date-matching)<br/>
* [CP 4.3 Subquery-based filtering](Choke-Points-for-a-GraphQL-Performance-Benchmark#cp-43-subquery-based-filtering)<br/>
* [CP 4.5 Multiple filter conditions](Choke-Points-for-a-GraphQL-Performance-Benchmark#cp-45-multiple-filter-conditions)<br/>

**Placeholders:** *$producerID; $date; $commentOfVendorkeyword*<br/>
**Placeholder types:** ID; Date; String<br/>
**Placeholder meaning:** *$producerID* is  the nr attribute of some producer; *$date* specifies a date; *$commentOfVendorKeyword* is the target string which is contained in the comment of vendor<br/>
**Possible values for the placeholders:** All producer IDs in the specific benchmark dataset can be used for *$producerID*; the value of $date can be any date from 2000-09-20 to 2006-12-23; the value of *$commentOfVendorKeyword* can be any word from dictionary 2 of BSBM (which contains around 90,000 words).<br/>
**Number of possible instances:** For a scale factor of *N*, we can generate *(N/50)\*(2285)\*90,000* instances of this query template, because per 1000 products, there are 12 vendors generated. In addition, the number of possible values for *$date* is 2285 (because the publishDate value of each vendor is a date in the range from 2000-09-20 to 2006-12-23), and the comment of vendor is a string with 20-50 terms, which is generated from 90,000 words.<br/>

## QT15

**Template file:** [./artifacts/queryTemplates/main/QT15.txt](https://github.com/LiUGraphQL/LinGBM/blob/master/artifacts/queryTemplates/main/QT15.txt)

**Description:**<br/>
Queries of this template return the number of offers of a given vendor.
 
These queries traverse a 1: N relationship from vendor to its offers, which has an average out-degree of 2000. Therefore, the result tree of such a query has 1 leaf node, the value of which around 2000.
This query template covers CP 5.2 (because of retrieve count of review scores).

**Choke points covered by this template:**
* [CP 5.2 Counting](Choke-Points-for-a-GraphQL-Performance-Benchmark#cp-52-counting)<br/>

**Placeholder:** *$vendorID* <br/>
**Placeholder type:** ID<br/>
**Placeholder meaning:** *$vendorID* is  the nr attribute of some vendors<br/>
**Possible values for the placeholder:** All vendor IDs can be used for this template.<br/>
**Number of possible instances:** For a scale factor of *N*, we can generate *N/100* instances of this query template, because per 1000 products, there are 12 vendors generated.<br/>

## QT16

**Template file:** [./artifacts/queryTemplates/main/QT16.txt](https://github.com/LiUGraphQL/LinGBM/blob/master/artifacts/queryTemplates/main/QT16.txt)

**Description:**<br/>
Queries of this template retrieve some aggregation values of price for all offers of a given vendor.
 
These queries traverse a 1: N relationship from vendor to its offers, which has an average out-degree of 2000. Therefore, the result tree of such a query has 1 leaf node that is calculated from around 2000 prices of vendors.
 
This query template covers CP 5.1 (because of retrieve count, sum, avg, max and min of review scores). 
 
**Choke points covered by this template:**
* [CP 5.1 Calculation-based aggregation](Choke-Points-for-a-GraphQL-Performance-Benchmark#cp-51-calculation-based-aggregation)<br/>

**Placeholder:** *$vendorID*<br/>
**Placeholder type:** ID<br/>
**Placeholder meaning:** *$vendorID* is  the nr attribute of some vendors<br/>
**Possible values for the placeholder:** All vendor IDs in the specific benchmark dataset can be used for this template.<br/>
**Number of possible instances:** For a scale factor of *N*, we can generate *N/100* instances of this query template, because per 1000 products, there are 12 vendors generated.<br/>
