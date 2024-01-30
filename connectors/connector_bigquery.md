# Big Query connector

## Connection configuration
### Configuration

* __type:__ bigquery
* __credentials:__ The authantication use a [google keyfile](https://googleapis.dev/python/google-api-core/latest/auth.html) encoded in base 64

:warning: it's highly recommanded to use a parameter to pass the credentials value

``` yaml
type: bigquery
credentials: {base 64 of keyfile}
```

### Exemple
``` yaml
bigquery_exemple:
  type: bigquery
  credentials: ewogICJ0eXBlIjogInNlcnZpY2VfYWNjb3VudCIsCiAgInByb2plY3RfaWQiOiAibXlvcmciLAogICJwcml2YXRlX2tleV9pZCI6ICIwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMCIsCiAgInByaXZhdGVfa2V5IjogIi0tLS0tQkVHSU4gUlNBIFBSSVZBVEUgS0VZLS0tLS1cbk1JSUNYQUlCQUFLQmdRQ1d1Z0pHMjhPYVhUdHdvd3ltV0h3dXdLclNRczFkSTc5S1RpbXBPczhVdFNMM09pNUNcblFBZExwLzUxTlRMWlFqVFFpUGVQU0d3eWRpdlFKVmIvdGFDNjV2OGZkQUdsWFNncnd1V0hpM0NUY3ZIdjlQWTJcbjZoYnhEeVdvbS9WLy9pNXNVbS9ubVZ6UXR5cDJMNWc1c0diVEtRL1cyck9qcERhVlJIMTZSejhDRHdJREFRQUJcbkFvR0FRMEZPb01XUSswRWNzNzdkZHlCR2tTb0JUdjdsMmVpSWc2UnE3SXRFT2E0MW92RkFFT20zRjZnblg2OVVcbk9DTlZvN05xRzNJcWJUM1RnUFlZWXROdG15a0hyYmlMYTQ1b0M1MFVyR2NTb3gzZVpqaHNhK0NMOFo4eXNVWXlcbnJZSDJtcXptbCs2aUsva0NlRVF5TkpkM09WNGVoSi9LRmJ6TW1uaWlQV3VPZm1rQ1FRREZocjNvZ3BzTXZvMTBcbnNlenJLWlFhR2ZxZG5NMWFicnJ6N3JwaVh3cDgrMEZ3bit2VW9CeTNFQlc5MVlxSWJuZ0MyZml3T2JSdGw4RlZcblpTZkh0Yk50QWtFQXcxaWROamhVMjZBMzVibmZSMnZwa2lLeFJSVVMvYWZUSHZlbW5jV0dPbmswVzhZbmFBZGxcbnpsY1JRYXRiSlFmRDFGREtFb0JDVmZkaUlIcnJzdk5oNndKQkFJd2o4ZDdoc3VIUzNBZWNLTXdiZnNFYUIyNEZcbmpzaUhZVXFwNkVEY3oxTW03Q0hjeEhQaGVSNEVZbmlCNWJ5d0s2TlNSSmU3Q1NEc0Z6WGdBOTQwTXUwQ1FDYkxcbitxMUNFdGhyd2E1R2RDbmpMTWh4UzNQRTg3aWRGRGthUm1VZlRjRmZRUjdaQkFxTkxaTUZoOC9iRUljU083cDNcbk1TcnJma0ZFbUtDS3lUVUpVWEVDUUhvV0c0ZXVLSWZGMnVLUWcxSWVNSERKTm5YdWcrcU41cE5nRFRvMjNqek9cbnhiNHEvNWlleGNvMkp4YVJJQUdBREVjK2NxVTg4Zm5ReGtyV2lPNzl2cnc9XG4tLS0tLUVORCBSU0EgUFJJVkFURSBLRVktLS0tLSIsCiAgImNsaWVudF9lbWFpbCI6ICJteXVzZXJAbXlvcmcuaWFtLmdzZXJ2aWNlYWNjb3VudC5jb20iLAogICJjbGllbnRfaWQiOiAiMDAwMDAwMDAwMDAwMDAiLAogICJhdXRoX3VyaSI6ICJodHRwczovL2FjY291bnRzLmdvb2dsZS5jb20vby9vYXV0aDIvYXV0aCIsCiAgInRva2VuX3VyaSI6ICJodHRwczovL29hdXRoMi5nb29nbGVhcGlzLmNvbS90b2tlbiIsCiAgImF1dGhfcHJvdmlkZXJfeDUwOV9jZXJ0X3VybCI6ICJodHRwczovL3d3dy5nb29nbGVhcGlzLmNvbS9vYXV0aDIvdjEvY2VydHMiLAogICJjbGllbnRfeDUwOV9jZXJ0X3VybCI6ICJodHRwczovL3d3dy5nb29nbGVhcGlzLmNvbS9yb2JvdC92MS9tZXRhZGF0YS94NTA5L215dXNlciU0MG15b3JnLmlhbS5nc2VydmljZWFjY291bnQuY29tIiwKICAidW5pdmVyc2VfZG9tYWluIjogImdvb2dsZWFwaXMuY29tIgp9
```

## Test case configuration
### Configuration
* __type:__ bigquery
* __connection:__ name of big query connection to use
* __query:__ the query to execute on big query

``` yaml
connection: {connection name}
type: bigquery
query: { query to execute }
```

### Exemple

``` yaml
Exemple BigQuery:
  source:
    connection: bigquery_exemple
    type: bigquery
    query: | 
        select * 
            from `rh.employees`
            where hire_date < "2000-01-01"
  expected:
    type: csv
    path: data/employees_before_2000.csv
```