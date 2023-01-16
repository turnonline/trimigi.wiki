To import data call **POST** `{agent.url}/api/v1/imports` with following payloads:

### Single kind import 
_Json payload:_
```javascript
{
      "comment": "Migration import of client.Person",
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
        }
      ]
    }
```

_Result:_
<table width="100%">
<tr>
<th colspan="4" align="left">global.Person</th>
</tr>
<tr>
<th>firstName:string</th>
<th>lastName:string</th>
<th>sex:string</th>
</tr>
<tr>
<td>Mice</td>
<td>Bike</td>
<td>MALE</td>
</tr>
</table>

### Single kind delete
To delete all records for specified kind set "clean": "DELETE". Some agents supports also "DROP" option which will drop whole table.

```javascript
{
  "pipelineOptions": [],
  "importSets": [
    {
      "kind": "City",
      "clean": "DELETE",
      "cleanBatchItemsLimit": "500"
    }
  ]
}
```