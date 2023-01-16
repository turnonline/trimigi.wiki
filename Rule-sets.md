Rule sets are used to filter specified rows from migration. Rule set consists from logical operation (AND, OR) and mathematical operation (equals, greater than, regexp,..). You can also create nested rule sets to implement complex filtration logic.

Supported logical operations:
* AND
* OR

Supported mathematical operations:
* eq (you can use also alias '=')
* lt (you can use also alias '<')
* lte (you can use also alias '<=')
* gt (you can use also alias '>')
* gte (you can use also alias '>=')
* regexp (regular expression)

## Operation 'AND'
Following rule set will accept only records which have name equals to 'John' and surname equals to 'Foo'

`name = 'John' AND surname = 'Foo'`

```javascript
"ruleGroups": {
   "operation": "AND",
   "rules": [
      {"property": "name", "operation": "eq", "value": "John"},
      {"property": "surnname", "operation": "eq", "value": "Foo"}
   ]
}
```

## Operation 'OR'
Following rule set will accept only records which have name equals to 'John' or 'Max'

`name = 'John' OR name = 'Max'`

```javascript
"ruleGroups": {
   "operation": "OR",
   "rules": [
      {"property": "name", "operation": "eq", "value": "John"},
      {"property": "name", "operation": "eq", "value": "Max"}
   ]
}
```

## Nested rule sets
Following rule set will accept only records which have name equals to 'John' and age equals to '25' or city equals to 'New York'.

`name = 'John' AND (age = '25' OR city = 'New York')`

```javascript
"ruleGroups": {
   "operation": "AND",
   "rules": [
      {"property": "name", "operation": "eq", "value": "John"}
   ], 
   "ruleGroups": {
      "operation": "OR",
      "rules": [
         {"property": "age", "operation": "eq", "value": "25"},
         {"property": "city", "operation": "eq", "value": "New York"}
      ] 
   }
}
```