### The schema allows the following queries:

```
type Query {
  Review(nr: ID!): Review
  Person(nr: ID!): Person
  Product(nr: ID!): Product
  Offer(nr: ID!): Offer
  offers(first: Int!, after: ID, order: [OffersSortingField]): [Offer]
  Vendor(nr:ID!): Vendor
  reviews(where: ReviewWhereInput, order: ReviewOrderByInput, first: Int, after: String): [Review]
  reviewsConnection(where: ReviewWhereInput): ReviewConnection!
}
```

### Object type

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

type Product {
  nr: ID!
  label: String
  comment: String
  offers: [Offer]
  producer: Producer
  type: ProductType
  productFeature(limit: Int): [ProductFeature]
  reviews(where: ReviewWhereInput, order: ReviewsSortingCriterion, first: Int, after: String): [Review]
}

type ProductType {
  nr: ID!
  label: String
  comment: String
  parent: ProductType
  products: [Product]
}

type ProductFeature {
  nr: ID!
  label: String
  comment: String
  products(limit: Int): [Product]
}

type Producer {
  nr: ID!
  label: String
  comment: String
  homepage: String
  country: Country
  products: [Product]
}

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

type Person {
  nr: ID!
  name: String
  mbox_sha1sum: String
  country: Country
  reviews: [Review]
}

type Productfeatureproduct{
  nr: ID!
  product: Product
  productFeature: ProductFeature
}

type Producttypeproduct{
  nr: ID!
  product: Product
  productType: ProductType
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

enum StringPattern {
    contains
    starts_with
    ends_with
}
```