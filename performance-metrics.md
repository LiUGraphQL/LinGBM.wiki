Performance metrics:
The three fundamental performance metrics of the LinGBM are:
* Query execution time (QET)
* Query response time (QRT)
* throughput (TP)

### 1.1 Metrics for Single query
**Average Query execution time (aQETq)**: Average time for executing an individual query multiple times against the server.
**Average Query Response time(aQRTq)**: the average time interval between client sending a query and starting receiving results when executing a single query multiple times

### 1.2 Metrics for queries on the base of the query template
**Average Query execution time per query type (aQETt)**: Average time for executing multiple query instances of one query template against the server.
**Overall Query execution time per query type (oQETt)**: Overall time for executing multiple query instances of one query template against the server
**Average Query Response time per query type (aQRTt)**: average time interval between client sending a query and starting receiving results when executing multiple query instance of one query template
**Throughput (TPt)**: the number of query instances of one query template that were processing per second.
