# Connections
## Elasticsearch

### Configuration

In your `.env` file, you can edit :

|variable|default|description|
|---|---|---|
|ELASTICSEARCH_DEFAULT_CONNECTION|default|the name of the default index for the connection (default / tests)|
|ELASTICSEARCH_INDEX_NAME|monitoring|the name used to create indexes and templates|
|ELASTICSEARCH_INDEX_NB_SHARDS|5|the number of shards by default of the index monitoring|
|ELASTICSEARCH_INDEX_NB_REPLICAS|3|the number of replicates by default of the index monitoring|
|ELASTICSEARCH_INDEX_REFRESH_INTERVAL|-1|the minimum refresh time of the index monitoring (disabled by default)|
|ELASTICSEARCH_INDEX_RESULTS_PREFIX|results|the prefix for the indexes and templates of the results of checks|
|ELASTICSEARCH_INDEX_RESULTS_PERIOD|monthly|the periodicity of the results index (daily, monthly, annualy)|
|ELASTICSEARCH_INDEX_RESULTS_SEPARATOR|.|the separator between the elements of the dates (`Y.m` / `Y-m` ...)|
|ELASTICSEARCH_INDEX_RESULTS_NB_SHARDS|15|the number of shards by default of the results index|
|ELASTICSEARCH_INDEX_RESULTS_NB_REPLICAS|3|the number of shards by default of the results index|
|ELASTICSEARCH_INDEX_RESULTS_REFRESH_INTERVAL|'60s'|the minimum refresh time of the results index|
|ELASTICSEARCH_HOST|localhost|the connection host to elasticsearch|
|ELASTICSEARCH_PORT|9200|the connection port at elasticsearch|
|ELASTICSEARCH_SCHEME|null|the elasticsearch connection protocol|
|ELASTICSEARCH_USER|null|login (if protected)|
|ELASTICSEARCH_PASS|null|password (if protected)|
|AWS_ELASTICSEARCH_ENABLED|false|pass to true if you use AWS|
|AWS_REGION|''|your AWS region|
|AWS_ACCESS_KEY_ID|''|your AWS access key|
|AWS_SECRET_ACCESS_KEY|''|your AWS secret key|

## Mode

|type|available|description|
|---|---|---|
|count|✓|Execute a "count" query and return the result|
|aggregations|✕|Execute an "aggregations" query and return the buckets|