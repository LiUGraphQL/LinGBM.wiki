This document provides an informal definition of how the elements of the [LinGBM GraphQL schema](LinGBM-GraphQL-Schema) map to the [database schema of the benchmark dataset](Datasets#relational-schema).

When designing the LinGBM GraphQL schema, we first have created an initial sketch of this schema that closely resembles the database schema. Thereafter, we have extended this initial version with additional fields and types that we needed to define [the query workloads of the benchmark](Query-Workloads-of-the-Benchmark).

In the following we first outline the general approach adopted to create the initial sketch of the LinGBM GraphQL schema. Thereafter, we define the mapping in detail by focusing on the object types of the schema, one after another.

***
#### Table of Contents
1. [**General Idea**](#general-idea)
2. [**The Mapping in Detail**](#the-mapping-in-detail)
	* [Vendor](#mapping-of-vendor-objects)
	* [Offer](#mapping-of-offer-objects)
	* [Product](#mapping-of-product-objects)
	* [ProductType](#mapping-of-producttype-objects)
	* [ProductFeature](#mapping-of-productfeature-objects)
	* [Producer](#mapping-of-producer-objects)
	* [Review](#mapping-of-review-objects)
	* [Person](#mapping-of-person-objects)
***

## General Idea
#### 1. Map Tables of Relational Models using Object Type
The object types of GraphQL schema map to the tables of Relational Models. That is, for every table in the relational model, there must exist an object type in the GrphQL schema whose the name is the same as the name of the table.

#### 2. Map attributes of Relational tables using Field

The attributes of the table could be mapped as fields of corresponding Object Type of GraphQL schema. If the attribute value is a scalar type or an enumeration type, then the type of field must be of that type; If the attribute is a non-nullable value, then the type of field is a non-nullable type.

#### 3. Map relationship of Relational Models using Feild
The relationship of the table can also be mapped as fields of the corresponding table. If the cardinality ratio is 1 to N, then the type of field is a list type (wrapping an object type). If the cardinality is X (could be 1 or N) to 1, then the type of field is an object type. If the relationship is a participation constraint, then the type of the field must be a non-nullable type.


## The Mapping in Detail

### Mapping of _Vendor_ Objects
#### Relevant part of the GraphQL schema:
```graphql
type Vendor {
  nr: ID!
  label: String
  comment: String
  homepage: String
  country: Country
  publisher: Int
  publishDate: Date
  offers: [Offer]
}

scalar Date
```
#### Relevant parts of the relational schema:
**Vendor** (<span style="border-bottom:1px solid black;">nr</span>, label, comment, homepage, country, publisher, publishDate)<br>
**Offer** (<span style="border-bottom:1px solid black;">nr</span>, <span style="border-bottom:1px dashed black;">product</span>, producer, <span style="border-bottom:1px dashed black;">vendor</span>, price, validFrom, validTo, deliveryDays, offerWebpage, publisher, publishDate)

#### Mapping:

The object type *Vendor* in the GraphQL schema corresponds to the table *Vendor* in the relational model. That is, for every row in the *Vendor* table, there exists an object of type *Vendor*. For this object, the values of its fields are determined as follows:

* The value of the field ***nr*** is the value of the attribute *nr* that the corresponding row has in the table *Vendor*;<br>
* The value of the field ***label*** is the value of the attribute *label* that corresponding row has in the table *Vendor*;<br>
* The value of the field ***comment*** is the value of the attribute *comment* that corresponding row has in the table *Vendor*;<br>
* The value of the field ***homepage*** is the value of the attribute *homepage* that corresponding row has in the table *Vendor*;<br>
* The value of the field ***country*** is the value of the attribute *country* that corresponding row has in the table *Vendor*;<br>
* The value of the field ***publisher*** is the value of the attribute *publisher* that corresponding row has in the table *Vendor*;<br>
* The value of the field ***publishDate*** is the value of the attribute *publishDate* that corresponding row has in the table *Vendor*;

* The value of the ***offers*** field is an array containing each *Offer* object ([created as described for the ***Offer*** type](https://github.com/LiUGraphQL/LinGBM/wiki/Mapping:-Relational-Schema-to-GraphQL-Schema#2-offer)) whose corresponding row in the ***Offers*** table has the *nr* attribute of this vendor as its 'vendor' attribute value.


### Mapping of _Offer_ Objects
#### Relevant part of the GraphQL schema:
```graphql
type Offer {
  nr: ID!
  price: Float
  validFrom: String
  validTo: String
  deliveryDays: Int
  offerWebpage: String
  product: Product
  vendor: Vendor
}
```
#### Relevant parts of the relational schema:

**Offer** (<span style="border-bottom:1px solid black;">nr</span>, <span style="border-bottom:1px dashed black;">product</span>, producer, <span style="border-bottom:1px dashed black;">vendor</span>, price, validFrom, validTo, deliveryDays, offerWebpage, publisher, publishDate)

**Vendor** (<span style="border-bottom:1px solid black;">nr</span>, label, comment, homepage, country, publisher, publishDate)<br>
**Product** (<span style="border-bottom:1px solid black;">nr</span>, label, comment, <span style="border-bottom:1px dashed black;">producer</span>, propertyNum1, propertyNum2, propertyNum3, propertyNum4, propertyNum5, propertyNum6, propertyTex1, propertyTex2, propertyTex3, propertyTex4, propertyTex5, propertyTex6, publisher, publishDate)

#### Mapping:

The object type *Offer* in the GraphQL schema corresponds to the table *Offer* in the relational model. That is, for every row in the *Offer* table, there exists an object of type *Offer*. For this object, the values of its fields are determined as follows:

* The value of the field ***nr*** is the value of the attribute *nr* that the corresponding row has in the table *Offer*;<br>
* The value of the field ***price*** is the value of the attribute *nr* that the corresponding row has in the table *Offer*;<br>
* The value of the field ***validFrom*** is the value of the attribute *nr* that the corresponding row has in the table *Offer*;<br>
* The value of the field ***validTo*** is the value of the attribute *nr* that the corresponding row has in the table *Offer*;<br>
* The value of the field ***deliveryDays*** is the value of the attribute *nr* that the corresponding row has in the table *Offer*;<br>
* The value of the field ***offerWebpage*** is the value of the attribute *nr* that the corresponding row has in the table *Offer*;


* The value of the field ***product*** is the value of the *Product* object ([created as described for the Product type](https://github.com/LiUGraphQL/LinGBM/wiki/Mapping%3A-Relational-Schema-to-GraphQL-Schema/_edit#3-product)) whose corresponding row in the *Product* table has the *nr* attribute, whose value is the same as the 'product' attribute value of this *Offer*.<br>
* The value of the field ***vendor*** is the value of the *Vendor* object ([created as described for the Vendor type](https://github.com/LiUGraphQL/LinGBM/wiki/Mapping%3A-Relational-Schema-to-GraphQL-Schema/_edit#1-vendor)) whose corresponding row in the *Vendor* table has the *nr* attribute, whose value is the same as the 'vendor' attribute value of this *Offer*. 

### Mapping of _Product_ Objects
#### Relevant part of the GraphQL schema:
```graphql
type Product {
  nr: ID!
  label: String
  comment: String
  offers: [Offer]
  producer: Producer
  type: ProductType
  productFeature: [ProductFeature] 
  reviews: [Review]
}
```
#### Relevant parts of the relational schema:
**Product** (<span style="border-bottom:1px solid black;">nr</span>, label, comment, <span style="border-bottom:1px dashed black;">producer</span>, propertyNum1, propertyNum2, propertyNum3, propertyNum4, propertyNum5, propertyNum6, propertyTex1, propertyTex2, propertyTex3, propertyTex4, propertyTex5, propertyTex6, publisher, publishDate)

**Offer** (<span style="border-bottom:1px solid black;">nr</span>, <span style="border-bottom:1px dashed black;">product</span>, producer, <span style="border-bottom:1px dashed black;">vendor</span>, price, validFrom, validTo, deliveryDays, offerWebpage, publisher, publishDate)<br>
**Producer** (<span style="border-bottom:1px solid black;">nr</span>, label, comment, homepage, country, publisher, publishDate)<br>
**ProductFeature** (<span style="border-bottom:1px solid black;">nr</span>, label, comment, publisher, publishDate)<br>
**ProductFeatureProduct** (<span style="border-bottom:1px solid black;">product</span>, <span style="border-bottom:1px solid black;">productFeature</span>)<br>
**ProductType** (<span style="border-bottom:1px solid black;">nr</span>, label, comment, parent, publisher, publishDate)<br>
**ProductTypeProduct** (<span style="border-bottom:1px solid black;">product</span>, <span style="border-bottom:1px solid black;">productType</span>)<br>
**Review** (<span style="border-bottom:1px solid black;">nr</span>, <span style="border-bottom:1px dashed black;">product</span>, producer, <span style="border-bottom:1px dashed black;">person</span>, reviewDate, title, text, language, rating1, rating2, rating3, rating4, publisher, publishDate, ratingSite)

#### Mapping:

The object type *Product* in the GraphQL schema corresponds to the table *Product* in the relational model. That is, for every row in the *Product* table, there exists an object of type *Product*. For this object, the values of its fields are determined as follows:

* The value of the field ***nr*** is the value of the attribute *nr* that the corresponding row has in the table *Product*;<br>
* The value of the field ***label*** is the value of the attribute *label* that the corresponding row has in the table *Product*;<br>
* The value of the field ***comment*** is the value of the attribute *comment* that the corresponding row has in the table *Product*;<br>

* The value of the ***offers*** field is an array containing each Offer object ([created as described for the Offer type](https://github.com/LiUGraphQL/LinGBM/wiki/Mapping%3A-Relational-Schema-to-GraphQL-Schema/_edit#2-offer)) whose corresponding row in the *Offer* table has the *nr* attribute of this product as its 'product' attribute value.<br>
* The value of the field ***producer*** is the value of the *Producer* object ([created as described for the Producer type](https://github.com/LiUGraphQL/LinGBM/wiki/Mapping%3A-Relational-Schema-to-GraphQL-Schema/_edit#6-producer)) whose corresponding row in the *Producer* table has *nr* attribute, whose value is the same as the 'producer' attribute value of this product.<br>
* The value of the field ***type*** is the value of the *ProductType* object ([created as described for the ProductType type](https://github.com/LiUGraphQL/LinGBM/wiki/Mapping%3A-Relational-Schema-to-GraphQL-Schema/_edit#4-producttype)) whose corresponding row in the *ProductType* table has the *nr* attribute, whose value is the value of the attribute 'productType' that the corresponding row has in the table *ProductTypeProduct*, 
where the corresponding row in the *ProductTypeProduct* table has the *nr* attribute of this *Product* as its 'product' attribute value.<br>
* The value of the field ***productFeature*** is an array containing each ProductFeature object ([created as described for the ProductFeature type](https://github.com/LiUGraphQL/LinGBM/wiki/Mapping%3A-Relational-Schema-to-GraphQL-Schema/_edit#5-productfeature)) whose corresponding row in the *ProductFeature* table has the *nr* attribute, whose value is the value of the attribute 'productFeature' that the corresponding row has in the table *ProductFeatureProduct*, where the corresponding row in the *ProductFeatureProduct* table has the *nr* attribute of this product as its 'product' attribute value.<br>
* The value of the ***reviews*** field is an array containing each *Review* object ([created as des cribed for the Review type](https://github.com/LiUGraphQL/LinGBM/wiki/Mapping%3A-Relational-Schema-to-GraphQL-Schema/_edit#7-review)) whose corresponding row in the *Review* table has the *nr* attribute of this *product* as its 'product' attribute value.


### Mapping of _ProductType_ Objects
#### Relevant part of the GraphQL schema:
```graphql
type ProductType {
  nr: ID!
  label: String
  comment: String
  parent: ProductType
  products: [Product]
}
```
#### Relevant parts of the relational schema:
**ProductType** (<span style="border-bottom:1px solid black;">nr</span>, label, comment, parent, publisher, publishDate)

**Product** (<span style="border-bottom:1px solid black;">nr</span>, label, comment, <span style="border-bottom:1px dashed black;">producer</span>, propertyNum1, propertyNum2, propertyNum3, propertyNum4, propertyNum5, propertyNum6, propertyTex1, propertyTex2, propertyTex3, propertyTex4, propertyTex5, propertyTex6, publisher, publishDate)<br>
**ProductTypeProduct** (<span style="border-bottom:1px solid black;">product</span>, <span style="border-bottom:1px solid black;">productType</span>)

#### Mapping:
The object type *ProductType* in the GraphQL schema corresponds to the table *ProductType* in the relational model. That is, for every row in the *ProductType* table, there exists an object of type *ProductType*. For this object, the values of its fields are determined as follows:

* The value of the field ***nr*** is the value of the attribute *nr* that the corresponding row has in the table *ProductType*;<br>
* The value of the field ***label*** is the value of the attribute *label* that the corresponding row has in the table *ProductType*;<br>
* The value of the field ***comment*** is the value of the attribute *comment* that the corresponding row has in the table *ProductType*;<br>

* The value of the field ***parent*** is the value of the *ProductType* object ([created as described for the parent type](https://github.com/LiUGraphQL/LinGBM/wiki/Mapping%3A-Relational-Schema-to-GraphQL-Schema/_edit#4-producttype)) whose corresponding row in the *ProductType* table has *nr* attribute, whose value is the same as the 'parent' attribute value of this *ProductType*.<br>
* The value of the field ***products*** is the value of the *Product* object ([created as described for the Product type](https://github.com/LiUGraphQL/LinGBM/wiki/Mapping%3A-Relational-Schema-to-GraphQL-Schema/_edit#3-product)) whose corresponding row in the *Product* table has the *nr* attribute, whose value is the value of the attribute 'product' that the corresponding row has in the table *ProductTypeProduct*, where the corresponding row in the *ProductTypeProduct* table has the *nr* attribute of this *ProductType* as its 'ProductType' attribute value.<br>


### Mapping of _ProductFeature_ Objects
#### Relevant part of the GraphQL schema:
```graphql
type ProductFeature {
  nr: ID!
  label: String
  comment: String
  products: [Product]
}
```
#### Relevant parts of the relational schema:
**ProductFeature** (<span style="border-bottom:1px solid black;">nr</span>, label, comment, publisher, publishDate)<br>
**Product** (<span style="border-bottom:1px solid black;">nr</span>, label, comment, <span style="border-bottom:1px dashed black;">producer</span>, propertyNum1, propertyNum2, propertyNum3, propertyNum4, propertyNum5, propertyNum6, propertyTex1, propertyTex2, propertyTex3, propertyTex4, propertyTex5, propertyTex6, publisher, publishDate)<br>
**ProductFeatureProduct** (<span style="border-bottom:1px solid black;">product</span>, <span style="border-bottom:1px solid black;">productFeature</span>)

#### Mapping:
The object type *ProductFeature* in the GraphQL schema corresponds to the table *ProductFeature* in the relational model. That is, for every row in the *ProductFeature* table, there exists an object of type *ProductFeature*. For this object, the values of its fields are determined as follows:

* The value of the field ***nr*** is the value of the attribute *nr* that the corresponding row has in the table *ProductFeature*;<br>
* The value of the field ***label*** is the value of the attribute *label* that the corresponding row has in the table *ProductFeature*;<br>
* The value of the field ***comment*** is the value of the attribute *comment* that the corresponding row has in the table *ProductFeature*;<br>

* The value of the field ***products*** is the value of the *Product* object ([created as described for the Product type](https://github.com/LiUGraphQL/LinGBM/wiki/Mapping%3A-Relational-Schema-to-GraphQL-Schema/_edit#3-product)) whose corresponding row in the *Product* table has the *nr* attribute, whose value is the value of the attribute 'product' that the corresponding row has in the table *ProductFeatureProduct*, where the corresponding row in the *ProductFeatureProduct* table has the *nr* attribute of this *ProductFeature* as its 'productFeature' attribute value.<br>


### Mapping of _Producer_ Objects
#### Relevant part of the GraphQL schema:
```graphql
type Producer {
  nr: ID!
  label: String
  comment: String
  homepage: String
  country: Country
  products: [Product]
}
```
#### Relevant parts of the relational schema:
**Producer** (<span style="border-bottom:1px solid black;">nr</span>, label, comment, homepage, country, publisher, publishDate)<br>
**Product** (<span style="border-bottom:1px solid black;">nr</span>, label, comment, <span style="border-bottom:1px dashed black;">producer</span>, propertyNum1, propertyNum2, propertyNum3, propertyNum4, propertyNum5, propertyNum6, propertyTex1, propertyTex2, propertyTex3, propertyTex4, propertyTex5, propertyTex6, publisher, publishDate)

#### Mapping:

The object type *Producer* in the GraphQL schema corresponds to the table *Producer* in the relational model. That is, for every row in the *Producer* table, there exists an object of type *Producer*. For this object, the values of its fields are determined as follows:

* The value of the field ***nr*** is the value of the attribute *nr* that the corresponding row has in the table *Producer*;<br>
* The value of the field ***label*** is the value of the attribute *label* that the corresponding row has in the table *Producer*;<br>
* The value of the field ***comment*** is the value of the attribute *comment* that the corresponding row has in the table *Producer*;<br>
* The value of the field ***homepage*** is the value of the attribute *homepage* that the corresponding row has in the table *Producer*;<br>
* The value of the field ***country*** is the value of the attribute *country* that the corresponding row has in the table *Producer*;<br>

* The value of the ***products*** field is an array containing each Product object ([created as described for the Product type](https://github.com/LiUGraphQL/LinGBM/wiki/Mapping%3A-Relational-Schema-to-GraphQL-Schema/_edit#3-product)) whose corresponding row in the *Product* table has the *nr* attribute of this producer as its 'producer' attribute value.<br>


### Mapping of _Review_ Objects
#### Relevant part of the GraphQL schema:
```graphql
type Review{
  nr: ID!
  title: String
  text: String
  reviewDate: Date
  rating1: Int
  rating2: Int
  rating3: Int
  rating4: Int
  publishDate: Date
  reviewFor: Product
  reviewer: Person
}
```
#### Relevant parts of the relational schema:
**Review** (<span style="border-bottom:1px solid black;">nr</span>, <span style="border-bottom:1px dashed black;">product</span>, producer, <span style="border-bottom:1px dashed black;">person</span>, reviewDate, title, text, language, rating1, rating2, rating3, rating4, publisher, publishDate, ratingSite)<br>
**Product** (<span style="border-bottom:1px solid black;">nr</span>, label, comment, <span style="border-bottom:1px dashed black;">producer</span>, propertyNum1, propertyNum2, propertyNum3, propertyNum4, propertyNum5, propertyNum6, propertyTex1, propertyTex2, propertyTex3, propertyTex4, propertyTex5, propertyTex6, publisher, publishDate)<br>
**Person** (<span style="border-bottom:1px solid black;">nr</span>, name, mbox_sha1sum, country, publisher, publishDate)

#### Mapping:
The object type *Review* in the GraphQL schema corresponds to the table *Review* in the relational model. That is, for every row in the *Review* table, there exists an object of type *Review*. For this object, the values of its fields are determined as follows:

* The value of the field ***nr*** is the value of the attribute *nr* that the corresponding row has in the table *Review*;<br>
* The value of the field ***title*** is the value of the attribute *title* that the corresponding row has in the table *Review*;<br>
* The value of the field ***text*** is the value of the attribute *text* that the corresponding row has in the table *Review*;<br>
* The value of the field ***reviewDate*** is the value of the attribute *reviewDate* that the corresponding row has in the table *Review*;<br>
* The value of the field ***rating1*** is the value of the attribute *rating1* that the corresponding row has in the table *Review*;<br>
* The value of the field ***rating2*** is the value of the attribute *rating2* that the corresponding row has in the table *Review*;<br>
* The value of the field ***rating3*** is the value of the attribute *rating3* that the corresponding row has in the table *Review*;<br>
* The value of the field ***rating4*** is the value of the attribute *rating4* that the corresponding row has in the table *Review*;<br>
* The value of the field ***publishDate*** is the value of the attribute *publishDate* that the corresponding row has in the table *Review*;<br>

* The value of the field ***reviewFor*** is the value of the *Product* object ([created as described for the Product type](https://github.com/LiUGraphQL/LinGBM/wiki/Mapping%3A-Relational-Schema-to-GraphQL-Schema/_edit#3-product)) whose corresponding row in the *Product* table has *nr* attribute, whose value is the same as the 'product' attribute value of this review.<br>
* The value of the field ***reviewer*** is the value of the *Person* object ([created as described for the Person type](https://github.com/LiUGraphQL/LinGBM/wiki/Mapping%3A-Relational-Schema-to-GraphQL-Schema/_edit#8-person)) whose corresponding row in the *Person* table has *nr* attribute, whose value is the same as the 'person' attribute value of this review.<br>


### Mapping of _Person_ Objects
#### Relevant part of the GraphQL schema:
```graphql
type Person {
  nr: ID!
  name: String
  mbox_sha1sum: String
  country: Country
  reviews: [Review]
}
```
#### Relevant parts of the relational schema:
**Review** (<span style="border-bottom:1px solid black;">nr</span>, <span style="border-bottom:1px dashed black;">product</span>, producer, <span style="border-bottom:1px dashed black;">person</span>, reviewDate, title, text, language, rating1, rating2, rating3, rating4, publisher, publishDate, ratingSite)<br>
**Person** (<span style="border-bottom:1px solid black;">nr</span>, name, mbox_sha1sum, country, publisher, publishDate)

#### Mapping:
The object type *Person* in the GraphQL schema corresponds to the table *Person* in the relational model. That is, for every row in the *Person* table, there exists an object of type *Person*. For this object, the values of its fields are determined as follows:

* The value of the field ***nr*** is the value of the attribute *nr* that the corresponding row has in the table *Person*;<br>
* The value of the field ***name*** is the value of the attribute *name* that the corresponding row has in the table *Person*;<br>
* The value of the field ***mbox_sha1sum*** is the value of the attribute *mbox_sha1sum* that the corresponding row has in the table *Person*;<br>
* The value of the field ***country*** is the value of the attribute *country* that the corresponding row has in the table *Person*;<br>

* The value of the ***reviews*** field is an array containing each Review object ([created as described for the Review type](https://github.com/LiUGraphQL/LinGBM/wiki/Mapping%3A-Relational-Schema-to-GraphQL-Schema/_edit#7-review)) whose corresponding row in the *Review* table has the *nr* attribute of this person as its 'person' attribute value.<br>