Transformers are used to transform migrated property into new value. Transformers can be added either before or after property conversion. You can specify it by phase property:
```javascript
"transformers": [{
   "phase": "pre-convert" // default value
   // "phase": "post-convert"
}]
```

There are several build in transformers for most common use cases:
* MigrationSetPropertyMapperTransformer
* MigrationSetPropertyBlobTransformer
* MigrationSetPropertyDateTransformer
* MigrationSetPropertyEncodingTransformer
* MigrationSetPropertyPatternTransformer
* MigrationSetPropertyGroovyTransformer

## MigrationSetPropertyMapperTransformer
It is used to map source value to target value with specified mappings (useful for enumerations):
```javascript
"transformers": [{
   "type": "mapper",
   "mappings": [
      { "source": "M", "target": "MALE" },
      { "source": "F", "target": "FEMALE" }
   ]
}]
```
Supported input values:
* java.lang.String

## MigrationSetPropertyBlobTransformer
Migrates byte arrays or blobs into string.
```javascript
"transformers": [{
   "type": "blob",
}]
```
Supported input values:
* byte array - byte[]
* java.sql.Blob
* java.sql.Clob

> See also: [MigrationSetPropertyEncodingTransformer](MigrationSetPropertyEncodingTransformer) - useful if you need to encode string into base64

## MigrationSetPropertyDateTransformer
Transforms date into string and vice versa. It can also convert date into epoch value.
```javascript
"transformers": [{
   "type": "date",
   "format": "dd-MM-yyyy", // if value is instance of Date it will be transformed to string via simple date formatter with specified format. If value is instance of String, it will be transformed (parsed) into Date via simple date formatter with specified format.
   "epoch": "false", // mark it to true if you wan to transform date value into number of milliseconds since January 1, 1970, 00:00:00 GMT
   "timeZone": "GMT", // time zone used for simple date formatter
}]
```
Supported input values:
* java.lang.String
* java.util.Date

## MigrationSetPropertyEncodingTransformer
Encode or decode byte array or string.
```javascript
"transformers": [{
   "type": "encoding",
   "operation": "encode", // supported values are - encode, decode
   "encodingType": "base64" // supported values are - base16, base32, base32Hex, base64, base64Url
}]
```
Supported input values:
* byte array - byte[]
* java.lang.String

## MigrationSetPropertyPatternTransformer
Use placeholders to enrich property
```javascript
"transformers": [{
   "type": "pattern",
   "pattern": "{target.namespace}:{target.kind}:{target.value}"
}]
```
Supported input values:
* java.lang.String

You can use placeholders in pattern field in format ${property-name}. Any exported property as well as enricher properties can be used as placeholders.

> See also: [MigrationSetPropertyEncodingTransformer](MigrationSetPropertyEncodingTransformer) - useful if you need to encode property into base64

## MigrationSetPropertyGroovyTransformer
Use groovy script to enrich property
```javascript
"transformers": [{
   "type": "groovy",
   "command": "def fullNumber = rootNumber + sequenceNumber
               ctx.put( 'fullNumber', fullNumber ); // add new property to context
               return value + fullNumber; // modify value"
}]
```
Supported input values:
* java.lang.String

You can use placeholders in groovy command field in format ${property-name}. Any exported property as well as enricher properties can be used as placeholders. Also variable 'value' is passed to command which contains current exported property. You must always return value which will be used for further processing (another transformer or converter). Optionally you can put to 'ctx' map and then in converter use this value instead of exported property.