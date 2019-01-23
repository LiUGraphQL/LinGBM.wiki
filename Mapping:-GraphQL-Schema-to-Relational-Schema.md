
The GraphQL schema map the relational schema based on the foreign key information in tables. An Object type in GraphQL schema corresponds to a table of the database schema. Each field in GraphQL schema can map to the column of the relational schema and relationship between tables.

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
  offers(limit: Int, offset: Int): [Offer]
}
```
#### relational schema:

**Vendor** (<span style="border-bottom:1px solid black;">nr</span>, label, comment, homepage, country, publisher, publishDate)
**Offer** (<span style="border-bottom:1px solid black;">nr</span>, <span style="border-bottom:1px dashed black;">product</span>, producer, <span style="border-bottom:1px dashed black;">vendor</span>, price, validFrom, validTo, deliveryDays, offerWebpage, publisher, publishDate)

#### Mapping:

```
Vendor: {
    offers(vendor, args, context){
        return context.db.all('SELECT nr,price,validFrom,validTo,deliveryDays,offerWebpage,vendor,product FROM Offer WHERE vendor = $id LIMIT $limit OFFSET $offset', {$id: vendor.nr, $limit: args.limit, $offset: args.limit})
    }
}
```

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
  product: Product @Offer(id: "product", relation: "nr")
  vendor: Vendor @Offer(id: "vendor", relation: "nr")
}
```
#### relational schema:
For table Offer, the primary key column is nr. Foreign key columns should be vendor and product, where Vendor and Product are the associated tables.

**Offer** (<span style="border-bottom:1px solid black;">nr</span>, <span style="border-bottom:1px dashed black;">product</span>, producer, <span style="border-bottom:1px dashed black;">vendor</span>, price, validFrom, validTo, deliveryDays, offerWebpage, publisher, publishDate)

**Vendor** (<span style="border-bottom:1px solid black;">nr</span>, label, comment, homepage, country, publisher, publishDate)
**Product** (<span style="border-bottom:1px solid black;">nr</span>, label, comment, <span style="border-bottom:1px dashed black;">producer</span>, propertyNum1, propertyNum2, propertyNum3, propertyNum4, propertyNum5, propertyNum6, propertyTex1, propertyTex2, propertyTex3, propertyTex4, propertyTex5, propertyTex6, publisher, publishDate)

#### Mapping:

```
Offer: {
    product(offer, args, context){
        return context.db.get('SELECT nr,label,comment,producer FROM Product WHERE nr = $id', {$id: offer.product});
    },
    vendor(offer, args, context){
        return context.db.get('SELECT nr,label,comment,homepage,country,publisher,publishDate FROM Vendor WHERE nr = $id', {$id: offer.vendor});
    }
}
```

### 3. Product
#### GraphQL schema:
```
type Product {
  nr: ID!
  label: String
  comment: String
  offers: [Offer] @Offer(id: "nr", relation: "product")
  producer: Producer @Product(id: "producer", relation: "nr")
  type: ProductType @Producttypeproduct(id: "productType", relation: "product")
  productFeature(limit: Int): [ProductFeature] @Productfeatureproduct(id: "productFeature", relation: "product")
  reviews(where: ReviewWhereInput, order: ReviewsSortingCriterion, first: Int, after: String): [Review] @Review(id: "nr", relation: "product")
}
```

#### relational schema:
**Product** (<span style="border-bottom:1px solid black;">nr</span>, label, comment, <span style="border-bottom:1px dashed black;">producer</span>, propertyNum1, propertyNum2, propertyNum3, propertyNum4, propertyNum5, propertyNum6, propertyTex1, propertyTex2, propertyTex3, propertyTex4, propertyTex5, propertyTex6, publisher, publishDate)

**Offer** (<span style="border-bottom:1px solid black;">nr</span>, <span style="border-bottom:1px dashed black;">product</span>, producer, <span style="border-bottom:1px dashed black;">vendor</span>, price, validFrom, validTo, deliveryDays, offerWebpage, publisher, publishDate)
**Producer** (<span style="border-bottom:1px solid black;">nr</span>, label, comment, homepage, country, publisher, publishDate)
**ProductFeature** (<span style="border-bottom:1px solid black;">nr</span>, label, comment, publisher, publishDate)
**ProductType** (<span style="border-bottom:1px solid black;">nr</span>, label, comment, parent, publisher, publishDate)
**Review** (<span style="border-bottom:1px solid black;">nr</span>, <span style="border-bottom:1px dashed black;">product</span>, producer, <span style="border-bottom:1px dashed black;">person</span>, reviewDate, title, text, language, rating1, rating2, rating3, rating4, publisher, publishDate, ratingSite)

#### Mapping:
```
Product: {
    producer(product, args, context){
        return context.db.get('SELECT nr,label,comment,homepage,country FROM Producer WHERE nr = $pr_id', {$pr_id: product.producer});
    },
    type(product, args, context){
        return context.db.get('SELECT nr,label,comment FROM producttype p LEFT JOIN producttypeproduct ptp on p.nr = ptp.productType WHERE ptp.product = $pr_id', {$pr_id: product.nr});
    },
    productFeature(product, args, context){
        return context.db.all('SELECT nr,label,comment FROM productfeature p LEFT JOIN productfeatureproduct pfp ON p.nr = pfp.productfeature WHERE pfp.product = $pr_id', {$pr_id: product.nr});
    },
    reviews(product, args, context) {
        return context.db.all('SELECT nr,title,text,reviewDate,rating1,rating2,rating3,rating4,product,person FROM Review WHERE product = $pr_id', {$pr_id: product.nr});
    },
    offers(product, args, context){
        return context.db.all('SELECT nr,price,validFrom,validTo,deliveryDays,offerWebpage,vendor,product FROM Offer WHERE product = $pr_id', {$pr_id:product.nr});
    }
}
```

### 4. ProductType
ProductType(nr, label, comment, parent, publisher, publishDate)
#### GraphQL schema:
```
type ProductType {
  nr: ID!
  label: String
  comment: String
  parent: ProductType
  products: [Product] @Producttypeproduct(id: "product", relation: "productType")
}
```
#### relational schema:
**ProductType** (<span style="border-bottom:1px solid black;">nr</span>, label, comment, parent, publisher, publishDate)

**Product** (<span style="border-bottom:1px solid black;">nr</span>, label, comment, <span style="border-bottom:1px dashed black;">producer</span>, propertyNum1, propertyNum2, propertyNum3, propertyNum4, propertyNum5, propertyNum6, propertyTex1, propertyTex2, propertyTex3, propertyTex4, propertyTex5, propertyTex6, publisher, publishDate)
**ProductTypeProduct** (<span style="border-bottom:1px solid black;">product</span>, <span style="border-bottom:1px solid black;">productType</span>)

#### Mapping:
```
ProductType: {
    products(productType, args, context){
        return context.db.all('SELECT nr,label,comment,producer FROM product p LEFT JOIN producttypeproduct ptp ON p.nr = ptp.product WHERE ptp.producttype = $tid;', {$tid: productType.nr});
    }
}
```

### 5. ProductFeature
#### GraphQL schema:
```
type ProductFeature {
  nr: ID!
  label: String
  comment: String
  products(limit: Int): [Product] @Productfeatureproduct(id: "product", relation: "productFeature")
}
```
#### relational schema:
**ProductFeature** (<span style="border-bottom:1px solid black;">nr</span>, label, comment, publisher, publishDate)
**Product** (<span style="border-bottom:1px solid black;">nr</span>, label, comment, <span style="border-bottom:1px dashed black;">producer</span>, propertyNum1, propertyNum2, propertyNum3, propertyNum4, propertyNum5, propertyNum6, propertyTex1, propertyTex2, propertyTex3, propertyTex4, propertyTex5, propertyTex6, publisher, publishDate)

#### Mapping:
```
ProductFeature: {
    products(feature, {limit}, context){
        return context.db.all('SELECT nr,label,comment,producer FROM product p LEFT JOIN productfeatureproduct pfp ON p.nr = pfp.product WHERE pfp.productfeature = $fid LIMIT $limit', {$fid: feature.nr, $limit: limit});
    }
}
```

### 6. Producer

#### GraphQL schema:
```
type Producer {
  nr: ID!
  label: String
  comment: String
  homepage: String
  country: Country
  products: [Product] @Product(id: "nr", relation: "producer")
}
```
#### relational schema:
**Producer** (<span style="border-bottom:1px solid black;">nr</span>, label, comment, homepage, country, publisher, publishDate)
**Product** (<span style="border-bottom:1px solid black;">nr</span>, label, comment, <span style="border-bottom:1px dashed black;">producer</span>, propertyNum1, propertyNum2, propertyNum3, propertyNum4, propertyNum5, propertyNum6, propertyTex1, propertyTex2, propertyTex3, propertyTex4, propertyTex5, propertyTex6, publisher, publishDate)

#### Mapping:
```
ProductType: {
    products(type, args, context){
        return context.db.all('SELECT nr,label,comment,producer FROM product p LEFT JOIN producttypeproduct ptp ON p.nr = ptp.product WHERE ptp.producttype = $tid', {$tid: type.nr});
        }
}
```
### 7. Review
#### GraphQL schema:
```
type Review implements Node{
  nr: ID!
  title: String
  text: String
  reviewDate: Date
  rating1: Int
  rating2: Int
  rating3: Int
  rating4: Int
  publishDate: Date
  reviewFor: Product @Review(id: "product", relation: "nr")
  reviewer: Person @Review(id: "person", relation: "nr")
}
```
#### relational schema:
**Review** (<span style="border-bottom:1px solid black;">nr</span>, <span style="border-bottom:1px dashed black;">product</span>, producer, <span style="border-bottom:1px dashed black;">person</span>, reviewDate, title, text, language, rating1, rating2, rating3, rating4, publisher, publishDate, ratingSite)
**Product** (<span style="border-bottom:1px solid black;">nr</span>, label, comment, <span style="border-bottom:1px dashed black;">producer</span>, propertyNum1, propertyNum2, propertyNum3, propertyNum4, propertyNum5, propertyNum6, propertyTex1, propertyTex2, propertyTex3, propertyTex4, propertyTex5, propertyTex6, publisher, publishDate)
**Person** (<span style="border-bottom:1px solid black;">nr</span>, name, mbox_sha1sum, country, publisher, publishDate)

#### Mapping:
```
Review: {
    reviewer(review, args, context) {
        return context.db.get('SELECT nr,name,mbox_sha1sum,country FROM Person WHERE nr = $pid', {$pid: review.person});
    },
    reviewFor(review, args, context) {
        return context.db.get('SELECT nr,label,comment,producer FROM Product WHERE nr= $pr_id', {$pr_id: review.product});
    }
}
```

### 8. Person
#### GraphQL schema:
```
type Person {
  nr: ID!
  name: String
  mbox_sha1sum: String
  country: Country
  reviews: [Review] @Review(id: "nr", relation: "person")
}
```
#### relational schema:
**Review** (<span style="border-bottom:1px solid black;">nr</span>, <span style="border-bottom:1px dashed black;">product</span>, producer, <span style="border-bottom:1px dashed black;">person</span>, reviewDate, title, text, language, rating1, rating2, rating3, rating4, publisher, publishDate, ratingSite)
**Person** (<span style="border-bottom:1px solid black;">nr</span>, name, mbox_sha1sum, country, publisher, publishDate)

#### Mapping:
```
Person: {
    reviews(person, args, context) {
        return context.db.all('SELECT nr,title,text,reviewDate,rating1,rating2,rating3
,rating4,product,person FROM Review WHERE person = $pid', {$pid:
person.nr});
    }
}
```

### 9. Productfeatureproduct
#### GraphQL schema:
```
type Productfeatureproduct{
  nr: ID!
  product: Product @Product(id: "nr", relation: "Productfeatureproduct")
  productFeature: ProductFeature @ProductFeature(id: "nr", relation: "Productfeatureproduct")
}
```

#### relational schema:
**ProductFeatureProduct** (<span style="border-bottom:1px solid black;">product</span>, <span style="border-bottom:1px solid black;">productFeature</span>)
**ProductFeature** (<span style="border-bottom:1px solid black;">nr</span>, label, comment, publisher, publishDate)
**Product** (<span style="border-bottom:1px solid black;">nr</span>, label, comment, <span style="border-bottom:1px dashed black;">producer</span>, propertyNum1, propertyNum2, propertyNum3, propertyNum4, propertyNum5, propertyNum6, propertyTex1, propertyTex2, propertyTex3, propertyTex4, propertyTex5, propertyTex6, publisher, publishDate)

#### Mapping:
```
Productfeatureproduct: {
    product(Productfeatureproduct, args, context) {
        return context.db.all('SELECT nr,label,comment,producer FROM Product WHERE nr = $id', {$id: Productfeatureproduct.product});
    },
    productFeature(Productfeatureproduct, args, context){
        return context.db.all('SELECT nr,label,comment FROM productfeature WHERE nr = $id', {$id: Productfeatureproduct.productFeature});
    }
}
```

### 10. ProductTypeProduct
#### GraphQL schema:
```
type Producttypeproduct{
  nr: ID!
  product: Product @Product(id: "nr", relation: "Productfeatureproduct")
  productType: ProductType @ProductType(id: "nr", relation: "Producttypeproduct")
}
```
#### relational schema:
**ProductTypeProduct** (<span style="border-bottom:1px solid black;">product</span>, <span style="border-bottom:1px solid black;">productType</span>)
**ProductType** (<span style="border-bottom:1px solid black;">nr</span>, label, comment, parent, publisher, publishDate)
**Product** (<span style="border-bottom:1px solid black;">nr</span>, label, comment, <span style="border-bottom:1px dashed black;">producer</span>, propertyNum1, propertyNum2, propertyNum3, propertyNum4, propertyNum5, propertyNum6, propertyTex1, propertyTex2, propertyTex3, propertyTex4, propertyTex5, propertyTex6, publisher, publishDate)

#### Mapping:
```
Producttypeproduct: {
    product(Producttypeproduct, args, context) {
        return context.db.all('SELECT nr,label,comment,producer FROM Product WHERE nr = $id', {$id: Producttypeproduct.product});
    },
    productFeature(Productfeatureproduct, args, context){
        return context.db.all('SELECT nr,label,comment FROM producttype WHERE nr = $id', {$id: Producttypeproduct.productFeature});
    }
}
```

### queries
#### GraphQL schema:
```
type Query { 
Review(nr: ID!): Review @Review(id: "nr", relation: "nr") 
Person(nr: ID!): Person @Person(id: "nr", relation: "nr") 
Product(nr: ID!): Product @Product(id: "nr", relation: "nr") 
Offer(nr: ID!): Offer @Offer(id: "nr", relation: "nr") 
offers(limit: Int, offset: Int, orderField: [OffersSortingField], slope:[sloping]): [Offer]
Vendor(nr:ID!): Vendor @Vendor(id: "nr", relation:"nr") 
reviews(reviewField: ReviewString, targetString: String, pattern: stringPattern): [Review] @Review(id: "nr", relation: "product")
}

enum OffersSortingField {
  nr
  product
  producer
  vendor
  price
  validFrom
  validTo
  deliveryDays
  deliveryDays
  offerWebpage
  publisher
  publishDate
}

enum sloping {
  ASC
  DESC
}

enum ReviewString {
    text
    title
}

enum stringPattern {
    contains
    starts_with
    ends_with
}
```
#### relational schema:
**Review** (<span style="border-bottom:1px solid black;">nr</span>, <span style="border-bottom:1px dashed black;">product</span>, producer, <span style="border-bottom:1px dashed black;">person</span>, reviewDate, title, text, language, rating1, rating2, rating3, rating4, publisher, publishDate, ratingSite)
**Person** (<span style="border-bottom:1px solid black;">nr</span>, name, mbox_sha1sum, country, publisher, publishDate)
**Product** (<span style="border-bottom:1px solid black;">nr</span>, label, comment, <span style="border-bottom:1px dashed black;">producer</span>, propertyNum1, propertyNum2, propertyNum3, propertyNum4, propertyNum5, propertyNum6, propertyTex1, propertyTex2, propertyTex3, propertyTex4, propertyTex5, propertyTex6, publisher, publishDate)
**Offer** (<span style="border-bottom:1px solid black;">nr</span>, <span style="border-bottom:1px dashed black;">product</span>, producer, <span style="border-bottom:1px dashed black;">vendor</span>, price, validFrom, validTo, deliveryDays, offerWebpage, publisher, publishDate)


#### Mapping:
```
Query: {
    Review: (_, {nr}, context){
        return context.db.get('SELECT nr,title,text,reviewDate,rating1,rating2,rating3,rating4,product,person FROM Review WHERE nr = $id', {$id: nr});
    },
    Person: (_, {nr}, context){
        return context.db.get('SELECT nr,name,mbox_sha1sum,country FROM Person WHERE nr = $pid', {$pid: nr});
    },
    Product: (_, {nr}, context){
        return context.db.get('SELECT nr,label,comment,producer FROM Product WHERE nr = $pr_id', {$pr_id: nr});
    },
    Offer: (_, {nr}, context){
        return context.db.get('SELECT nr,price,validFrom,validTo,deliveryDays,offerWebpage,vendor,product FROM Offer WHERE nr = $id', {$id: nr});
    },
    offers: (_, args, context){
        return context.db.get('SELECT nr,price,validFrom,validTo,deliveryDays,offerWebpage,vendor,product FROM Offer LIMIT $limit OFFSET $offset order by $field $slope', {$limit: args.limit, $offset: args.limit, $field: args.orderField, $slope: args.slope});
    },
    vendor(_, {nr}, context){
        return context.db.get('SELECT nr,label,comment,homepage,country,publisher,publishDate FROM Vendor WHERE nr = $id', {$id: nr});
    },
    reviews(_, args, context){
        if(args.pattern === 'starts_with'){
            return context.db.all('SELECT nr,title,text,reviewDate,rating1,rating2,rating3,rating4,product,person FROM Review WHERE $reviewField LIKE '{$targetString}%'', {$reviewField: args.reviewField, $targetString: args.targetString});
        }
        else if(args.pattern === 'ends_with'){
            return context.db.all('SELECT nr,title,text,reviewDate,rating1,rating2,rating3,rating4,product,person FROM Review WHERE $reviewField LIKE '%{$targetString}'', {$reviewField: args.reviewField, $targetString: args.targetString});
        }
        else if(args.pattern === 'contains'){
            return context.db.all('SELECT nr,title,text,reviewDate,rating1,rating2,rating3,rating4,product,person FROM Review WHERE $reviewField LIKE '%{$targetString}%'', {$reviewField: args.reviewField, $targetString: args.targetString});
        }
    }
}
```