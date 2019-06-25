### The schema allows the following queries

```
type Query 
{
  review(nr: ID!): Review
  product(nr: ID!): Product
  offer(nr: ID!): Offer
  producer(nr: ID!): Producer
  vendor(nr:ID!): Vendor
  offers(where: OfferWhereInput, limit: Int, order: [OrderFieldInput]): [Offer]
  reviewSearch(field: ReviewFieldInput!, criterion: StringCriterion!, pattern: String!): [Review]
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
  publisher: Int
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
  offers(where: offerWhereInput): [Offer]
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
  price: PriceAggregationOfOffers!
}
```
#### PriceAggregationOfOffers
```
type PriceAggregationOfOffers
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
  code: Code!
}
```

#### scalar Date

### input types

#### OrderFieldInput
```
input OrderFieldInput
{
  orderField1: OffersSortingField
  orderField2: OffersSortingField
}
```
#### OfferWhereInput
```
union OfferWhereInput = AndExp|OrExp|NotExp|FieldExp
```
#### AndExp
```
input AndExp{
  AND: [OfferWhereInput]
}
```
#### OrExp
```
input OrExp{
  OR: [OfferWhereInput]
}
```
#### NotExp
```
input NotExp{
  NOT: OfferWhereInput
}
```
#### FieldExp
```
input FieldExp{
  vendor: VendorFieldInput
}
```

#### VendorFieldInput
```
input VendorFieldInput
{
  nr: ID
  comment: StringMatching
  publishDate: DateMatching
}
```
#### DateMatching
```
input DateMatching
{
  criterion: DateCriterion
  date: Date
}

```
#### StringMatching
```
input StringMatching
{
  criterion: StringCriterion
  pattern: String
}

```
#### ReviewSortingCriterion
```
input ReviewSortingCriterion
{
  field: ReviewFieldInput
  direction: SortDirection
}
```

### Enumeration types

#### OffersSortingField
```
enum OffersSortingField 
{ 
  nr
  price
  validFrom
  validTo
  deliveryDays
  offerWebpage
  publisher
  publishDate
}

```

#### ReviewFieldInput
```
enum ReviewFieldInput {
  title
  text
}
```
#### StringCriterion
```
enum StringCriterion {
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

#### SortDirection
```
enum SortDirection 
{
  ASC
  DESC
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

