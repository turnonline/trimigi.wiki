To migrate data call **POST** `{agent.url}/api/v1/migrations` with following payloads
(for this example we will migrate data from SQL to mongo with following structures):

### SQL structures - schema _global_:

**PersData**
- id (NUMERIC)
- name (VARCHAR)
- surname (VARCHAR)
- sexType (VARCHAR)

|id |name  |surname|sexType|
|---|------|-------|-------|
|1  |John  |Foo    |M      |
|2  |Mice  |Bike   |M      |
|3  |Nicole|Brown  |F      |
|4  |Susan |Graves |F      |
|5  |Dan   |Lovejoy|M      |

**AddrData**
- id (NUMERIC)
- strt (VARCHAR)
- strtNumber (VARCHAR)
- town (VARCHAR)
- persId (NUMERIC) // foreign key to PersData

|id |strt           |strtNumber|town     |persId|
|---|---------------|----------|----------|------|
|10 |Wisteria Lane  |34        |New York  |1     |
|20 |Frederic Street|1A        |Boston    |2     |
|30 |Woodbery St    |432       |Washington|3     |
|40 |Ager Rd        |100       |Phoenix   |4     |
|50 |Franklin St    |67        |Denver    |5     |

### Mongo structures - database _client_:

**Person**
- id (key)
- firstName (string)
- lastName (string)
- sex (string)

**Address**
- street (string)
- streetNumber (string)
- city (string)

## Simple example
_Json payload:_
```javascript
{
  "pipelineOptions": [
    { "name": "clean", "value": "DELETE"},
    { "name": "cleanBatchItemsLimit", "value": "50"},
    { "name": "targetAgent", "value": "DATASTORE"},
    { "name": "targetAgentUrl", "value": "<target-agent-base-url>"}
  ],
  "migrationSets": [
    {
      "comment": "Migration import of client.Person",
      "source": {
        "namespace": "trimigi",
        "kind": "PersData"
      },
      "target": {
        "namespace": "client",
        "kind": "Person"
      },
      "enricherGroups": [
        {
          "enrichers": [
            {
              "type": "database",
              "name": "address",
              "query": "select * from trimigi.AddrData where persid=:id",
              "namedParameters": [
                {
                  "name": "id",
                  "value": "${id}"
                }
              ]
            }
          ]
        }
      ],
      "properties": [
        {
          "sourceProperty": "name",
          "targetType": "string",
          "targetProperty": "firstName"
        },
        {
          "sourceProperty": "surname",
          "targetType": "string",
          "targetProperty": "lastName"
        },
        {
          "sourceProperty": "sexType",
          "targetType": "string",
          "targetProperty": "sex",
          "transformers": [
            {
              "type": "mapper",
              "mappings": [
                {
                  "source": "M",
                  "target": "MALE"
                },
                {
                  "source": "F",
                  "target": "FEMALE"
                }
              ]
            }
          ]
        },
        {
          "targetType": "list",
          "targetProperty": "addresses",
          "targetValue": [
            {
              "targetType": "object",
              "targetValue": [
                {
                  "sourceProperty": "address.row[*].strt",
                  "targetType": "string",
                  "targetProperty": "street"
                },
                {
                  "sourceProperty": "address.row[*].strtNumber",
                  "targetType": "string",
                  "targetProperty": "streetNumber"
                },
                {
                  "sourceProperty": "address.row[*].town",
                  "targetType": "string",
                  "targetProperty": "city"
                }
              ]
            }
          ]
        }
      ]
    }
  ]
}
```

_Result:_

Databse **client:person** (first result example)

```javascript
{
    "_id": ObjectID("5d9cf91188f0a1519646932c"),
    "firstName": "Mice",
    "lastName": "Bike",
    "sex": "MALE",
    "address": {
        "streetNumber": "1A",
        "city": "Boston",
        "street": "Frederic Street"
    }
}
```

## Dry run
For testing purposes you do not have to import data into target datasource. There is 'dryRun' pipeline option to disable data import.

_Json payload:_
```javascript
{
  "pipelineOptions": [{ "name": "dryRun", "value": "true"}],
  "migrationSets": [..]
}
```
_Result:_
You will see this json (as single line) in source agent console:
```javascript
{
  "pipelineOptions": [],
  "importSets": [
    {
      "comment": "Migration import of client.Person",
      "clean": false,
      "namespace": "client",
      "kind": "Person",
      "syncDateProperty": "syncDate",
      "properties": [
        {
          "name": "firstName",
          "type": "string",
          "value": "John"
        },
        {
          "name": "lastName",
          "type": "string",
          "value": "Foo"
        },
        {
          "name": "sex",
          "type": "string",
          "value": "MALE"
        },
        {
          "name": "address",
          "type": "object",
          "value": [
            {
              "name": "street",
              "type": "string",
              "value": "Wisteria Lane"
            },
            {
              "name": "streetNumber",
              "type": "string",
              "value": "20"
            },
            {
              "name": "city",
              "type": "string",
              "value": "New York"
            }
          ]
        }
      ]
    },
    {
      "comment": "Migration import of client.Person",
      "clean": false,
      "namespace": "client",
      "kind": "Person",
      "syncDateProperty": "syncDate",
      "properties": [
        {
          "name": "firstName",
          "type": "string",
          "value": "Mice"
        },
        {
          "name": "lastName",
          "type": "string",
          "value": "Bike"
        },
        {
          "name": "sex",
          "type": "string",
          "value": "MALE"
        },
        {
          "name": "address",
          "type": "object",
          "value": [
            {
              "name": "street",
              "type": "string",
              "value": "Frederic Street"
            },
            {
              "name": "streetNumber",
              "type": "string",
              "value": "1A"
            },
            {
              "name": "city",
              "type": "string",
              "value": "Boston"
            }
          ]
        }
      ]
    },
    {
      "comment": "Migration import of client.Person",
      "clean": false,
      "namespace": "client",
      "kind": "Person",
      "syncDateProperty": "syncDate",
      "properties": [
        {
          "name": "firstName",
          "type": "string",
          "value": "Nicole"
        },
        {
          "name": "lastName",
          "type": "string",
          "value": "Brown"
        },
        {
          "name": "sex",
          "type": "string",
          "value": "FEMALE"
        },
        {
          "name": "address",
          "type": "object",
          "value": [
            {
              "name": "street",
              "type": "string",
              "value": "Woodbery St"
            },
            {
              "name": "streetNumber",
              "type": "string",
              "value": "432"
            },
            {
              "name": "city",
              "type": "string",
              "value": "Washington"
            }
          ]
        }
      ]
    },
    {
      "comment": "Migration import of client.Person",
      "clean": false,
      "namespace": "client",
      "kind": "Person",
      "syncDateProperty": "syncDate",
      "properties": [
        {
          "name": "firstName",
          "type": "string",
          "value": "Susan"
        },
        {
          "name": "lastName",
          "type": "string",
          "value": "Graves"
        },
        {
          "name": "sex",
          "type": "string",
          "value": "FEMALE"
        },
        {
          "name": "address",
          "type": "object",
          "value": [
            {
              "name": "street",
              "type": "string",
              "value": "Ager Rd"
            },
            {
              "name": "streetNumber",
              "type": "string",
              "value": "100"
            },
            {
              "name": "city",
              "type": "string",
              "value": "Phoenix"
            }
          ]
        }
      ]
    },
    {
      "comment": "Migration import of client.Person",
      "clean": false,
      "namespace": "client",
      "kind": "Person",
      "syncDateProperty": "syncDate",
      "properties": [
        {
          "name": "firstName",
          "type": "string",
          "value": "Dan"
        },
        {
          "name": "lastName",
          "type": "string",
          "value": "Lovejoy"
        },
        {
          "name": "sex",
          "type": "string",
          "value": "MALE"
        },
        {
          "name": "address",
          "type": "object",
          "value": [
            {
              "name": "street",
              "type": "string",
              "value": "Franklin St"
            },
            {
              "name": "streetNumber",
              "type": "string",
              "value": "67"
            },
            {
              "name": "city",
              "type": "string",
              "value": "Denver"
            }
          ]
        }
      ]
    }
  ]
}
```

More examples:
* To learn more about rule sets go to: https://github.com/turnonline/trimigi/wiki/Rule-sets
* To learn more about enrichers go to: https://github.com/turnonline/trimigi/wiki/Enrichers
* To learn more about transformers go to: https://github.com/turnonline/trimigi/wiki/Transformers
* To learn more about pipeline options go to: https://github.com/turnonline/trimigi/wiki/Pipeline-options