The data schema of the benchmark consists of the following artifacts.
* [Datasets](Datasets): a synthetic dataset that can be generated in different sizes, in the form of an SQL database or an RDF graph;
* [GraphQL schema](https://github.com/LiUGraphQL/LinGBM/blob/master/artifacts/apischema.graphql): a schema for a GraphQL API that may provide access to any version of the benchmark dataset;
* [Schema mapping](Mapping-of-GraphQL-Schema-to-Relational-Schema): a definition of how the elements of the GraphQL schema map to the database schema of the benchmark dataset.