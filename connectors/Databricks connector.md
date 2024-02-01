# Connection configuration
## Configuration

* __type:__ databricks
* __token:__ a token generated from databricks. See the [documentation](https://docs.databricks.com/en/dev-tools/auth/pat.html)
* __hostname:__ url to databricks
* __database:__ name of the database
* __http_path:__ the value is available on [JDBC/ODBC](https://docs.databricks.com/en/integrations/compute-details.html) settings 

:warning: it's highly recommanded to use a [parameter](/Custom-parameters) to pass the token value

``` yaml
type: databricks
token: {databricks token}
hostname: {host name}
database: {database name}
http_path: {http path}
```

## Exemple
``` yaml
databricks_exemple:
  type: databricks
  hostname: adb-myproject.8.azuredatabricks.net
  database: default
  token: dapi00000000000000000000000000000000
  http_path: /sql/1.0/warehouses/da000000000000000
```

# Test case configuration
## Configuration
* __type:__ databricks
* __connection:__ name of databricks connection to use
* __query:__ the sql query to execute on databricks

``` yaml
connection: {connection name}
type: bigquery
query: { query to execute }
```

## Exemple

``` yaml
Exemple BigQuery:
  source:
    connection: databricks_exemple
    type: databricks
    query: | 
        select * 
            from `rh.employees`
            where hire_date < "2000-01-01"
  expected:
    type: csv
    path: data/employees_before_2000.csv
```