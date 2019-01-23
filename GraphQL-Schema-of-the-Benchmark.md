### The schema allows the following queries:

```
type Query {
  Review(nr: ID!): Review @Review(id: "nr", relation: "nr")
  Person(nr: ID!): Person @Person(id: "nr", relation: "nr")
  Product(nr: ID!): Product @Product(id: "nr", relation: "nr")
  Offer(nr: ID!): Offer @Offer(id: "nr", relation: "nr")
  offers(first: Int!, after: ID, order: [OffersSortingField]): [Offer]
  Vendor(nr:ID!): Vendor @Vendor(id: "nr", relation:"nr")
  reviews(where: ReviewWhereInput, order: ReviewOrderByInput, first: Int, after: String): [Review] @Review(id: "nr", relation: "product")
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
  product: Product @Offer(id: "product", relation: "nr")
  vendor: Vendor @Offer(id: "vendor", relation: "nr")
}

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

type ProductType {
  nr: ID!
  label: String
  comment: String
  parent: ProductType
  products: [Product] @Producttypeproduct(id: "product", relation: "productType")
}

type ProductFeature {
  nr: ID!
  label: String
  comment: String
  products(limit: Int): [Product] @Productfeatureproduct(id: "product", relation: "productFeature")
}

type Producer {
  nr: ID!
  label: String
  comment: String
  homepage: String
  country: Country
  products: [Product] @Product(id: "nr", relation: "producer")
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
  reviewFor: Product @Review(id: "product", relation: "nr")
  reviewer: Person @Review(id: "person", relation: "nr")
}

type Person {
  nr: ID!
  name: String
  mbox_sha1sum: String
  country: Country
  reviews: [Review] @Review(id: "nr", relation: "person")
}

type Productfeatureproduct{
  nr: ID!
  product: Product @Product(id: "nr", relation: "Productfeatureproduct")
  productFeature: ProductFeature @ProductFeature(id: "nr", relation: "Productfeatureproduct")
}

type Producttypeproduct{
  nr: ID!
  product: Product @Product(id: "nr", relation: "Productfeatureproduct")
  productType: ProductType @ProductType(id: "nr", relation: "Producttypeproduct")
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