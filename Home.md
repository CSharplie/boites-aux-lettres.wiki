# What is Ploosh?

Ploosh is yaml based framework used to automatized the testing process in data projects. 


## Connectors
| Type      | Connectors |
|-----------|:----------|
| Databases | [![Big Query](images/bigquery.png)](Big-Query-connector) [![Databricks](images/databricks.png)](Databricks-connector) [![Snowflake](images/snowflake.png)](Snowflake-connector) [![Sql Server](images/mssql.png)](SQL-Server-connector) [![PostgreSQL](images/postgresql.png)](PostgreSQL-connector) [![MySQL](images/mysql.png)](MySQL-connector)
| Files     | [![CSV](images/csv.png)](CSV-connector)
| Others    | [![CSV](images/empty.png)](Empty-connector)
| Not yet but soon    | ![Excel](images/excel.png) ![JSON](images/JSON.png) ![Oracle](images/oracle.png) 

# Get started

## Steps
1. Install Ploosh package
2. Setup connection file
3. Setup test cases
4. Run tests
4. Get results

## Install Ploosh package
Install from [PyPi](https://pypi.org/project/ploosh/) package manager:
``` shell
pip install ploosh
```

:warning: To use Microsoft SQL Server connector on linux please follow the instructions to add the [ODBC driver](SQL-Server-connector)

## Setup connection file
Add a yaml file with name "connections.yml" and following content:
``` yaml
mssql_getstarted:
  type: mssql
  hostname: my_server_name.database.windows.net
  database: my_database_name
  username: my_user_name
  // using a parameter is highly recommanded
  password: $var.my_sql_server_password 
```

## Setup test cases
Add a folder "test_cases" with a yaml file with any name. In this exemple "exemple.yaml". Add the following content:

``` yaml
Test aggregated data:
  source:
    connection: mssql_getstarted
    type: mssql
    query: | 
        select [gender], right([email], len(email) - charindex('@', [email])) as [domain], count(*) as [count]
        from [dbo].[accounts]
        group by [gender], right([email], len(email) - charindex('@', email))
  expected:
    type: csv
    path: ./data/test_target_agg.csv

Test rejected data:
  source:
    connection: mssql_getstarted
    type: mssql
    query: | 
        select * 
        from [dbo].[accounts_rejected] 
        where [reject_date] = cast(getdate() as date)
  expected:
    type: empty
```

## Run tests
``` shell
ploosh --connections "connections.yml" --cases "test_cases" --p_my_sql_server_password "mypassword"
```

## Test results