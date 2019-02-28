### The schema allows the following queries

```
type Query { 
    Review(nr: ID!): Review
    Person(nr: ID!): Person
    Product(nr: ID!): Product
    Offer(nr: ID!): Offer 
    offers(limit: Int, offset: Int, orderField: [OffersSortingField], direction:[direction]): [Offer]
    Vendor(nr:ID!): Vendor
    reviews(reviewField: [ReviewField], targetString: String, pattern: [FilterPattern]): [Review] 
}
```

### Enumeration types

#### OffersSortingField
```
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
```

#### direction
```
enum direction {
  ASC
  DESC
}
```

#### ReviewField
```
enum ReviewField {
    text
    title
}
```
#### FilterPattern
```
enum FilterPattern {
    contains
    starts_with
    ends_with
}
```

### Object type

#### Vendor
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
```
#### Offer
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
#### Product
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
#### ProductType
```
type ProductType {
  nr: ID!
  label: String
  comment: String
  parent: ProductType
  products: [Product]
}
```
#### ProductFeature
```
type ProductFeature {
  nr: ID!
  label: String
  comment: String
  products: [Product]
}
```
#### Producer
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
#### Review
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
#### Person
```
type Person {
  nr: ID!
  name: String
  mbox_sha1sum: String
  country: Country
  reviews: [Review]
}
```