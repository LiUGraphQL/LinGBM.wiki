We first introduce the general rules of how we map relational schema to GraphQL schema, then describe the mapping details of the example dataset.

## Rules:
#### 1. Map Tables of Relational Models using Object Type
The object types of GraphQL schema map to the tables of Relational Models. That is, for every table in the relational model, there must exist an object type in the GrphQL schema whose the name is the same as the name of the table.

#### 2. Map attributes of Relational tables using Field

The attributes of the table could be mapped as fields of corresponding Object Type of GraphQL schema. If the attribute value is a scalar type or an enumeration type, then the type of field must be of that type; If the attribute is a non-nullable value, then the type of field is a non-nullable type.

#### 3. Map relationship of Relational Models using Feild
The relationship of the table can also be mapped as fields of the corresponding table. If the cardinality ratio is 1 to N, then the type of field is a list type (wrapping an object type). If the cardinality is X (could be 1 or N) to 1, then the type of field is an object type. If the relationship is a participation constraint, then the type of the field must be a non-nullable type.

## Mapping details
### 1. Vendor

#### GraphQL schema:
```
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
#### relational schema:

**Vendor** (<span style="border-bottom:1px solid black;">nr</span>, label, comment, homepage, country, publisher, publishDate)<br>
**Offer** (<span style="border-bottom:1px solid black;">nr</span>, <span style="border-bottom:1px dashed black;">product</span>, producer, <span style="border-bottom:1px dashed black;">vendor</span>, price, validFrom, validTo, deliveryDays, offerWebpage, publisher, publishDate)

#### Mapping:

The object type *Vendor* in the GraphQL schema corresponds to the table *Vendor* in the relational model. That is, for every row in the *Vendor* table, there exists an object of type *Vendor*. For this object, the values of its fields are determined as follows:

* The value of the field ***nr*** is the value of the attribute *nr* that the corresponding row has in the table *Vendor*;

Field ***label*** of Object type *Vendor* maps to the attribute *label* of table *Vendor*, where the type of field *label* is **String**, a scalar type;<br>
Field ***comment*** of Object type *Vendor* maps to the attribute *comment* of table *Vendor*, where the type of field *comment* is **String**, a scalar type;<br>
Field **homepage** of Object type *Vendor* maps to the attribute *homepage* of table *Vendor*, where the type of field *homepage* is **String**, a scalar type;<br>
Field ***country*** of Object type *Vendor* maps to the attribute *country* of table *Vendor*, where the type of field *country* is an **enumeration** type;<br>
Field ***publisher*** of Object type *Vendor* maps to the attribute *publisher* of table *Vendor*, where the type of field *publisher* is **Int**, a scalar type;<br>
Field ***publishDate*** of Object type *Vendor* maps to the attribute *publishDate* of table *Vendor*, where the type of field *publishDate* is a specified custom scalar type **Date**.

* The value of the ***offers*** field is an array containing each *Offer* object ([created as described for the ***Offer*** type](https://github.com/LiUGraphQL/LinGBM/wiki/Mapping:-Relational-Schema-to-GraphQL-Schema#2-offer)) whose corresponding row in the ***Offers*** table has the *nr* attribute of this vendor as its 'vendor' attribute value.

### 2. Offer

#### GraphQL schema:
```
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
#### relational schema:

**Offer** (<span style="border-bottom:1px solid black;">nr</span>, <span style="border-bottom:1px dashed black;">product</span>, producer, <span style="border-bottom:1px dashed black;">vendor</span>, price, validFrom, validTo, deliveryDays, offerWebpage, publisher, publishDate)

**Vendor** (<span style="border-bottom:1px solid black;">nr</span>, label, comment, homepage, country, publisher, publishDate)<br>
**Product** (<span style="border-bottom:1px solid black;">nr</span>, label, comment, <span style="border-bottom:1px dashed black;">producer</span>, propertyNum1, propertyNum2, propertyNum3, propertyNum4, propertyNum5, propertyNum6, propertyTex1, propertyTex2, propertyTex3, propertyTex4, propertyTex5, propertyTex6, publisher, publishDate)

#### Mapping:

Object type *Offer* in GraphQL schema corresponds to the table *Offer* in the relational model. 

Field ***nr*** of Object type *Offer* maps to the attribute *nr* of the table *Offer*, where field *nr* is a non-nullable value of **ID** type;<br>
Field ***price*** of Object type *Offer* maps to the attribute *price* of table *Offer*, where the type of field *price* is **Float**, a scalar type;<br>
Field ***validFrom*** of Object type *Offer* maps to the attribute *validFrom* of table *Offer*, where the type of field *validFrom* is **String**, a scalar type;<br>
Field **validTo** of Object type *Offer* maps to the attribute *validTo* of table *Offer*, where the type of field *validTo* is **String**, a scalar type;<br>
Field ***deliveryDays*** of Object type *Offer* maps to the attribute *deliveryDays* of table *Offer*, where the type of field *deliveryDays* is an **Int** type;<br>
Field ***offerWebpage*** of Object type *Offer* maps to the attribute *offerWebpage* of table *Offer*, where the type of field *offerWebpage* is **String**, a scalar type;


Field ***product*** of Object type *Offer* maps to the foreign key *product* of table *Offer*, which refers to the table *Product* in the relational model, where the type of field *product* is an object type.<br> 
Field ***vendor*** of Object type *Offer* maps to the foreign key *vendor* of table *Offer*, which refers to the table *Vendor* in the relational model, where the type of field *vendor* is an object type. 

### 3. Product
#### GraphQL schema:
```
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

#### relational schema:
**Product** (<span style="border-bottom:1px solid black;">nr</span>, label, comment, <span style="border-bottom:1px dashed black;">producer</span>, propertyNum1, propertyNum2, propertyNum3, propertyNum4, propertyNum5, propertyNum6, propertyTex1, propertyTex2, propertyTex3, propertyTex4, propertyTex5, propertyTex6, publisher, publishDate)

**Offer** (<span style="border-bottom:1px solid black;">nr</span>, <span style="border-bottom:1px dashed black;">product</span>, producer, <span style="border-bottom:1px dashed black;">vendor</span>, price, validFrom, validTo, deliveryDays, offerWebpage, publisher, publishDate)<br>
**Producer** (<span style="border-bottom:1px solid black;">nr</span>, label, comment, homepage, country, publisher, publishDate)<br>
**ProductFeature** (<span style="border-bottom:1px solid black;">nr</span>, label, comment, publisher, publishDate)<br>
**ProductFeatureProduct** (<span style="border-bottom:1px solid black;">product</span>, <span style="border-bottom:1px solid black;">productFeature</span>)<br>
**ProductType** (<span style="border-bottom:1px solid black;">nr</span>, label, comment, parent, publisher, publishDate)<br>
**ProductTypeProduct** (<span style="border-bottom:1px solid black;">product</span>, <span style="border-bottom:1px solid black;">productType</span>)<br>
**Review** (<span style="border-bottom:1px solid black;">nr</span>, <span style="border-bottom:1px dashed black;">product</span>, producer, <span style="border-bottom:1px dashed black;">person</span>, reviewDate, title, text, language, rating1, rating2, rating3, rating4, publisher, publishDate, ratingSite)

#### Mapping:


Object type *Product* in GraphQL schema corresponds to the table *Product* in the relational model. 

Field ***nr*** of Object type *Product* maps to the attribute *nr* of the table *Product*, where field *nr* is a non-nullable value of **ID** type; <br>
Field ***label*** of Object type *Product* maps to the attribute *label* of table *Product*, where the type of field *label* is **String**, a scalar type;<br>
Field ***comment*** of Object type *Product* maps to the attribute *comment* of table *Product*, where the type of field *comment* is **String**, a scalar type;

Field ***offers*** of Object type *Product* maps to the table *Offer* in the relational model, where field *offers* is a **list** type (wrapping an object type *Offer*).<br>
Field ***producer*** of Object type *Product* maps to the foreign key *producer* of table *Product*, which refers to the table *Producer* in the relational model, where the type of field *producer* is an object type. <br>
Field ***type*** of Object type *Product* maps to the foreign key *productType* of intermediate table *ProductTypeProduct*, which refers to the table *ProductType* in the relational model. The type of field *type* is an object type.<br>
Field ***productFeature*** of Object type *Product* maps to the foreign key *productFeature* of intermediate table *ProductFeatureProduct*, which refers to the table *ProductFeature* in the relational model. The type of field *productFeature* is a **list** type (wrapping an object type *ProductFeature*).<br>
Field ***reviews*** of Object type *Product* maps to the table *Review* in the relational model, where field *reviews* is a **list** type (wrapping an object type *Review*).

### 4. ProductType
ProductType(nr, label, comment, parent, publisher, publishDate)
#### GraphQL schema:
```
type ProductType {
  nr: ID!
  label: String
  comment: String
  parent: ProductType
  products: [Product]
}
```
#### relational schema:
**ProductType** (<span style="border-bottom:1px solid black;">nr</span>, label, comment, parent, publisher, publishDate)

**Product** (<span style="border-bottom:1px solid black;">nr</span>, label, comment, <span style="border-bottom:1px dashed black;">producer</span>, propertyNum1, propertyNum2, propertyNum3, propertyNum4, propertyNum5, propertyNum6, propertyTex1, propertyTex2, propertyTex3, propertyTex4, propertyTex5, propertyTex6, publisher, publishDate)<br>
**ProductTypeProduct** (<span style="border-bottom:1px solid black;">product</span>, <span style="border-bottom:1px solid black;">productType</span>)

#### Mapping:
Object type *ProductType* in GraphQL schema corresponds to the table *ProductType* in the relational model. 

Field ***nr*** of Object type *ProductType* maps to the attribute *nr* of the table *ProductType*, where field *nr* is a non-nullable value of **ID** type; <br>
Field ***label*** of Object type *ProductType* maps to the attribute *label* of table *ProductType*, where the type of field *label* is **String**, a scalar type;<br>
Field ***comment*** of Object type *ProductType* maps to the attribute *comment* of table * ProductType*, where the type of field *comment* is **String**, a scalar type;

Field ***parent*** of Object type *ProductType* maps to the attribute *parent* of table * ProductType*, where the type of field *parent* is an object type, *ProductType*;<br>
Field ***products*** of Object type *ProductType* maps to the foreign key *product* of intermediate table *ProductTypeProduct*, which refers to the table *Product* in the relational model. The type of field *products* is a **list** type (wrapping an object type *Product*).

### 5. ProductFeature
#### GraphQL schema:
```
type ProductFeature {
  nr: ID!
  label: String
  comment: String
  products: [Product]
}
```
#### relational schema:
**ProductFeature** (<span style="border-bottom:1px solid black;">nr</span>, label, comment, publisher, publishDate)<br>
**Product** (<span style="border-bottom:1px solid black;">nr</span>, label, comment, <span style="border-bottom:1px dashed black;">producer</span>, propertyNum1, propertyNum2, propertyNum3, propertyNum4, propertyNum5, propertyNum6, propertyTex1, propertyTex2, propertyTex3, propertyTex4, propertyTex5, propertyTex6, publisher, publishDate)<br>
**ProductFeatureProduct** (<span style="border-bottom:1px solid black;">product</span>, <span style="border-bottom:1px solid black;">productFeature</span>)

#### Mapping:
Object type *ProductFeature* in GraphQL schema corresponds to the table *ProductFeature* in the relational model. 

Field ***nr*** of Object type *ProductFeature* maps to the attribute *nr* of the table *ProductFeature*, where field *nr* is a non-nullable value of **ID** type;<br> 
Field ***label*** of Object type *ProductFeature* maps to the attribute *label* of table *ProductFeature*, where the type of field *label* is **String**, a scalar type;<br>
Field ***comment*** of Object type *ProductFeature* maps to the attribute *comment* of table *ProductFeature*, where the type of field *comment* is **String**, a scalar type;

Field ***products*** of Object type *ProductType* maps to the foreign key *product* of intermediate table *ProductFeatureProduct*, which refers to the table *Product* in the relational model. The type of field *products* is a **list** type (wrapping an object type *Product*).

### 6. Producer

#### GraphQL schema:
```
type Producer {
  nr: ID!
  label: String
  comment: String
  homepage: String
  country: Country
  products: [Product]
}
```
#### relational schema:
**Producer** (<span style="border-bottom:1px solid black;">nr</span>, label, comment, homepage, country, publisher, publishDate)<br>
**Product** (<span style="border-bottom:1px solid black;">nr</span>, label, comment, <span style="border-bottom:1px dashed black;">producer</span>, propertyNum1, propertyNum2, propertyNum3, propertyNum4, propertyNum5, propertyNum6, propertyTex1, propertyTex2, propertyTex3, propertyTex4, propertyTex5, propertyTex6, publisher, publishDate)

#### Mapping:

Object type *Producer* in GraphQL schema corresponds to the table *Producer* in the relational model. 

Field ***nr*** of Object type *Producer* maps to the attribute *nr* of the table *Producer*, where field *nr* is a non-nullable value of **ID** type;<br>
Field ***label*** of Object type *Producer* maps to the attribute *label* of table *Producer*, where the type of field *label* is **String**, a scalar type;<br>
Field ***comment*** of Object type *Producer* maps to the attribute *comment* of table *Producer*, where the type of field *comment* is **String**, a scalar type;<br>
Field **homepage** of Object type *Producer* maps to the attribute *homepage* of table *Producer*, where the type of field *homepage* is **String**, a scalar type;<br>
Field ***country*** of Object type *Producer* maps to the attribute *country* of table *Producer*, where the type of field *country* is an **enumeration** type;

Field ***products*** of Object type *Producer* maps to the table *Product* in the relational model. The type of field *products* is a **list** type (wrapping an object type *Product*).

### 7. Review
#### GraphQL schema:
```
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
#### relational schema:
**Review** (<span style="border-bottom:1px solid black;">nr</span>, <span style="border-bottom:1px dashed black;">product</span>, producer, <span style="border-bottom:1px dashed black;">person</span>, reviewDate, title, text, language, rating1, rating2, rating3, rating4, publisher, publishDate, ratingSite)<br>
**Product** (<span style="border-bottom:1px solid black;">nr</span>, label, comment, <span style="border-bottom:1px dashed black;">producer</span>, propertyNum1, propertyNum2, propertyNum3, propertyNum4, propertyNum5, propertyNum6, propertyTex1, propertyTex2, propertyTex3, propertyTex4, propertyTex5, propertyTex6, publisher, publishDate)<br>
**Person** (<span style="border-bottom:1px solid black;">nr</span>, name, mbox_sha1sum, country, publisher, publishDate)

#### Mapping:
Object type *Review* in GraphQL schema corresponds to the table *Review* in the relational model. 

Field ***nr*** of Object type *Review* maps to the attribute *nr* of the table *Review*, where field *nr* is a non-nullable value of **ID** type;<br>
Field ***title*** of Object type *Review* maps to the attribute *label* of table *Review*, where the type of field *title* is **String**, a scalar type;<br>
Field ***text*** of Object type *Review* maps to the attribute *comment* of table *Review*, where the type of field *text* is **String**, a scalar type;<br>
Field ***reviewDate*** of Object type *Review* maps to the attribute *reviewDate* of table *Review*, where the type of field *reviewDate* is a specified custom scalar type **Date**;<br>
Field ***rating1*** of Object type *Review* maps to the attribute *rating1* of table *Review*, where the type of field *text* is **Int**, a scalar type;<br>
Field ***rating2*** of Object type *Review* maps to the attribute *rating2* of table *Review*, where the type of field *text* is **Int**, a scalar type;<br>
Field ***rating1*** of Object type *Review* maps to the attribute *rating1* of table *Review*, where the type of field *text* is **Int**, a scalar type;<br>
Field ***rating4*** of Object type *Review* maps to the attribute *rating4* of table *Review*, where the type of field *text* is **Int**, a scalar type;<br>
Field ***publishDate*** of Object type *Review* maps to the attribute *publishDate* of table *Review*, where the type of field *publishDate* is a specified custom scalar type **Date**.

Field ***reviewFor*** of Object type *Review* maps to the foreign key *product* of table *Review*, which refers to the table *Product* in the relational model, where the type of field *reviewFor* is an object type. <br>
Field ***reviewer*** of Object type *Review* maps to the foreign key *person* of table *Review*, which refers to the table *Person* in the relational model, where the type of field *reviewer* is an object type. 

### 8. Person
#### GraphQL schema:
```
type Person {
  nr: ID!
  name: String
  mbox_sha1sum: String
  country: Country
  reviews: [Review]
}
```
#### relational schema:
**Review** (<span style="border-bottom:1px solid black;">nr</span>, <span style="border-bottom:1px dashed black;">product</span>, producer, <span style="border-bottom:1px dashed black;">person</span>, reviewDate, title, text, language, rating1, rating2, rating3, rating4, publisher, publishDate, ratingSite)<br>
**Person** (<span style="border-bottom:1px solid black;">nr</span>, name, mbox_sha1sum, country, publisher, publishDate)

#### Mapping:
Object type *Person* in GraphQL schema corresponds to the table *Person* in the relational model. 

Field ***nr*** of Object type *Person* maps to the attribute *nr* of the table *Person*, where field *nr* is a non-nullable value of **ID** type;<br>
Field ***name*** of Object type *Person* maps to the attribute *name* of table *Person*, where the type of field *name* is **String**, a scalar type;<br>
Field ***mbox_sha1sum*** of Object type *Person* maps to the attribute *mbox_sha1sum* of table *Person*, where the type of field *comment* is **String**, a scalar type;<br>
Field ***country*** of Object type *Person* maps to the attribute *country* of table *Person*, where the type of field *country* is an **enumeration** type;

Field ***reviews*** of Object type *Producer* maps to the table *Review* in the relational model. The type of field *reviews* is a **list** type (wrapping an object type *Review*).