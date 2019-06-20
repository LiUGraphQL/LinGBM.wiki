### The schema allows the following queries

```
type Query 
{
Review(nr: ID!): Review
Product(nr: ID!): Product
Offer(nr: ID!): Offer
Producer(nr: ID!): Producer
Vendor(nr:ID!): Vendor
offers(where: [offerWhereInput], limit: Int, order: [orderFieldInput]): [Offer]
reviewSearch(field: [ReviewFieldInput], criterion: [matchCriterion], pattern: String): [Review]
}
```

### Object type

#### Vendor
```
type Vendor 
{
  nr: ID!
  label: String
  comment: String
  homepage: String
  country: Country
  publisher: Int
  publishDate: Date
  offers(limit: Int, offset: Int): [Offer]
  
  offersConnection:CollectionOfEdgesToOffers

}
```
#### Offer
```
type Offer 
{
  nr: ID!
  price: Float
  validFrom: Date
  validTo: Date
  deliveryDays: Int
  offerWebpage: String
  Publisher: Int
  publishDate: Date
  product: Product
  vendor: Vendor
}
```
#### Product
```
type Product 
{
  nr: ID!
  label: String
  comment: String
  producer: Producer
  type: ProductType
  features: [ProductFeature]
  publishDate: Date
  reviews(order:[ReviewSortingCriterion]): [Review]
  offers(where: [offerWhereInput]): [Offer]
}
```
#### ProductType
```
type ProductType 
{
  nr: ID!
  label: String
  comment: String
  parent: ProductType
  products: [Product]
}
```
#### ProductFeature
```
type ProductFeature 
{
  nr: ID!
  label: String
  comment: String
  products: [Product]
}
```
#### Producer
```
type Producer 
{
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
type Review
{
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
type Person 
{
  nr: ID!
  name: String
  mbox_sha1sum: String
  country: Country
}
```
#### CollectionOfEdgesToOffers
```
type CollectionOfEdgesToOffers 
{
  aggregate: AggregateOffers!
}
```
#### AggregateOffers
```
type AggregateOffers 
{
  count: Int!
  Price: PriceAggregationOfOffers!
}
```
#### PriceAggregationOfOffers
```
Type PriceAggregationOfOffers
{
  sum: Float!
  avg: Float!
  max: Float!
  min: Float!
}
```
#### Country
```
type Country 
{
  code: Code
}
```

#### scalar Date

### input types

#### orderFieldInput
```
Input orderFieldInput
{
  orderField1: OffersSortingField
  orderField2: OffersSortingField
}
```
#### offerWhereInput
```
input offerWhereInput
{
  AND: [offerWhereInput]
  OR: [offerWhereInput]
  NOT: offerWhereInput
  vendor: vendorFieldInput
}

```

#### vendorFieldInput
```
input vendorFieldInput
{
  nr: ID
  comment: [StringMatching]
  publishDate: [DateMatching] 
}
```
#### DateMatching
```
Input DateMatching
{
  criterion: DateCriterion
  date: Date
}

```
#### StringMatching
```
Input StringMatching
{
  criterion: StringCriterion
  pattern: String
}

```
#### ReviewSortingCriterion
```
Input ReviewSortingCriterion
{
  Field: ReviewFieldInput
  Direction: SortDirection
}
```

### Enumeration types

#### OffersSortingField
```
enum OffersSortingField 
{ nr
price
validFrom
validTo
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

#### ReviewFieldInput
```
enum ReviewFieldInput 
{
  nr
  title
  text
  reviewDate
  rating1
  rating2
  rating3
  rating4
  publishDate
}
```

#### SortDirection
```
enum SortDirection 
{
  ASC
  DESC
}
```
#### StringCriterion
```
enum StringCriterion 
{
    CONTAINS
    START_with
    END_with
    EQUALS  
}
```
#### DateCriterion
```
enum DateCriterion 
{
    BEFORE
    AFTER
    EQUALS
}
```
#### Code
```
enum Code
{
  US
  UK
  JP
  CN
  DE
  FR
  ES
  RU
  KR
  AT
}
```

