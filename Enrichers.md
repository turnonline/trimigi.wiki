Enrichers are used to enrich exported data (context) with additional data. Typical use case is to select person address when you want to export to mongo as embedded object from sql. Usually address table is in separate table so you have to load address for actual parent via additional select.

There are several build in enrichers for most common use cases:
* MigrationSetDatabaseSelectEnricher
* MigrationSetRestEnricher
* MigrationSetGroovyEnricher

You can group enrichers (create complex tree hierarchies) and execute every group in sequence or parallel. 

## MigrationSetDatabaseSelectEnricher
It is used to enrich context data with additional database select. Enricher defines these properties:
* name - name of enricher - it will be used as prefix when putting result of query to context
* query - database query - you can use named parameters as ':property'
* namedParameters - name is used to bind query parameter and value will replace that value in select. If value is used as '${property}', value will be loaded from context, If value is plain text it will be replaced as is.
* enricherGroups - recursive call to enricher groups

```javascript
"enricherGroups": [{
  "enrichers": [{
    "type": "database",
    "name": "address",
    "query": "select * from global.AddrData where persid=:id",
    "namedParameters": [{
      "name": "id",
      "value": "${id}"
    }]
  }]
}]
```

## MigrationSetRestEnricher
It is used to enrich context data with remote rest call. Expected response is json. Json data will be flatted an put to context. Enricher defines these properties:
* name - name of enricher - it will be used as prefix when putting result of query to context
* url - remote url - you can use query parameters as ':property'
* queryParameters - name is used as query parameter name and value as query parameter value. If value is used as '${property}', value will be loaded from context, If value is plain text it will be replaced as is.. You can also specify converter (defaults is 'string'). Supported converters are:
    * string - take value as is
    * date - format loaded value from context as date - yyyy-MM-dd
    * datetime - format loaded value from context as dateteim - yyyy-MM-dd'T'HH:mm:ss.SSSX
* enricherGroups - recursive call to enricher groups

```javascript
"enricherGroups": [{
  "enrichers": [{
    "type": "rest",
    "name": "data",
    "query": "http://remote.com/api",
    "queryParameters": [{
      "name": "id",
      "value": "id"
    }]
  }]
}]
```

## MigrationSetGroovyEnricher
It is used to enrich context data with groovy shell. Enricher defines these properties:
* name - name of enricher - it will be used as prefix when putting result of query to context
* command - qroovy command. It can access context to read and also to write
* enricherGroups - recursive call to enricher groups

```javascript
"enricherGroups": [{
  "enrichers": [{
    "type": "groovy",
    "name": "groovyData",
    "command": "def fullNumber = rootNumber + sequenceNumber
                ctx.put( 'fullNumber', fullNumber ); // add new property to context"
  }]
}]
```