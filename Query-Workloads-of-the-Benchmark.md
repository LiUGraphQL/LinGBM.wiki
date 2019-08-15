The basis of the LinGBM query workloads are [16 templates of GraphQL queries](Query-Templates-of-the-Benchmark). This mix of query templates has been hand-crafted to cover all the [choke points](Choke-Points-for-a-GraphQL-Performance-Benchmark) that have been identified in the initial [design phase of the benchmark](Introduction-to-the-LinGBM-Project#methodology).

The query templates contain one or more placeholders for values that exist in the generated [benchmark datasets](Datasets). Hence, to instantiate any of the templates into an actual query, every placeholder has to be substituted by one of the possible values. The query workloads consist of such queries obtained by instantiating the templates.

In addition to the [textual definition of the query templates](Query-Templates-of-the-Benchmark), the templates are defined in the GraphQL query language. That is, every template is defined as a GraphQL query with variables that represent the placeholders of the template. These template GraphQL queries are expressed in terms of the [LinGBM GraphQL schema](LinGBM-GraphQL-Schema) and can be found in the directory [./artifacts/queryTemplates/main/](https://github.com/LiUGraphQL/LinGBM/tree/master/artifacts/queryTemplates/main) of the LinGBM github repository. The [LinGBM Query Generator](https://github.com/LiUGraphQL/LinGBM/tree/master/tools/querygen) can be used to generate actual GraphQL queries as instances of this, and any other, GraphQL-based representation of the query templates.

### Query Workloads for Scenario 1
As mentioned above, the GraphQL-based representation of the query templates uses the [LinGBM GraphQL schema](LinGBM-GraphQL-Schema). This schema has been defined specifically for the first of the [two scenarios captured by LinGBM](Introduction-to-the-LinGBM-Project#scenarios). Hence, instantiating this GraphQL-based representation of the query templates gives us query workloads for tests in the context of this first scenario. We consider two classes of such workloads:
1. **Workloads for experiments that focus on a fine-grain analysis of _response times_ achieved by GraphQL servers:** such workloads consist of one (or very few) instances per query template.
	* A concrete version of such a workload that can be used in combination with any benchmark dataset of scale factor _100_ or greater can be found at: **TODO**
2. **Workloads for experiments to analyze _throughput_ of GraphQL-based client-server systems:** such workloads consist of many instances per query template.
	* A concrete version of such a workload that can be used in combination with any benchmark dataset of scale factor _1000_ or greater can be found at: **TODO**

### Query Workloads for Scenario 2
TODO ...