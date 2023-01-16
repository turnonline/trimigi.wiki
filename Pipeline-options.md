Pipeline options are used to configure apache beam dataflow. There are pipeline option configurations for every use case:

* org.ctoolkit.agent.beam.MigrationPipelineOptions
* org.ctoolkit.agent.beam.ImportPipelineOptions

Both pipeline options extends following base options:

* org.apache.beam.sdk.options.PipelineOptions
* org.ctoolkit.agent.beam.JdbcPipelineOptions
* org.ctoolkit.agent.beam.ElasticsearchPipelineOptions
* org.ctoolkit.agent.beam.MongoPipelineOptions

## PipelineOptions
Pipeline options are standard options provided by apache beam. You can set various properties like 'jobName', 'userAgent' and so on, but most important is runner. By default `org.apache.beam.sdk.options.PipelineOptions.DirectRunner` is used. This runner is used for testing purposes, but you can use it also for jobs which are not to complex to execute - thus creation of parallel runner will be too complicated. To set custom runner use following code:
```javascript
"pipelineOptions": [
    { "name": "filesToStage", "value": "/app.jar"},
    { "name": "runner", "value": "SparkRunner"},
    { "name": "sparkMaster", "value": "spark://spark-master:7077"} // delegate job execution to spark cluster
    // { "name": "sparkMaster", "value": "local[n]"} // create n workers as new Thread inside agent
]
```

> Currently only DirectRunner and SparkRunner are supported

## ExtraOptionsPipelineOptions
Extra pipeline options are constructed from MigrationBatch/ImportBatch.pipelineOptions and from system environments. For both cases they must start with `xoptions` prefix. Note that if you do not put this prefix to MigrationBatch/ImportBatch.pipelineOptions initialisation will fail because it wont recognise that property.
Extra options are added into migration context, so you can access them for instance in your enricher.

### Configuration via pipelineOptions:
```javascript
"pipelineOptions": [
   { "name": "xoptions.extraParam", "value": "foo"},
]
```

### Configuration via system enviroments:
```bash
-Dxoptions.dbSchema=test
```

## JdbcPipelineOptions
Jdbc pipeline options are used to configure jdbc connection per job.
```javascript
"pipelineOptions": [
   { "name": "jdbcUrl", "value": "jdbc:mysql://localhost:3306"},
   { "name": "jdbcUsername", "value": "root"},
   { "name": "jdbcPassword", "value": "admin123"},
   { "name": "jdbcDriver", "value": "com.mysql.cj.jdbc.Driver"}
]
```

> You can configure jdbc globaly for agent by setting system property for java process - namely: -DjdbcUrl, -DjdbcUsername, -DjdbcPassword, -DjdbcDriver. Settings will by overriden by pipeline options provided via json configuration.

## ElasticsearchPipelineOptions
Elasticsearch pipeline options are used to configure elasticsearch connection per job.
```javascript
"pipelineOptions": [
   { "name": "elasticsearchHosts", "value": "http://localhost:9200"}
]
```

> You can configure elasticsearch globally for agent by setting system property for java process - namely: -DelasticsearchHosts. Settings will by overriden by pipeline options provided via json configuration.

## MongoPipelineOptions
Mongo pipeline options are used to configure mongo connection per job.
```javascript
"pipelineOptions": [
   { "name": "mongoUri", "value": "mongodb://root:admin123@localhost:27017"}
]
```

> You can configure mongo globally for agent by setting system property for java process - namely: -DmongoUri. Settings will by overriden by pipeline options provided via json configuration.

## MigrationPipelineOptions
Migration pipeline options are used to configure migration job.
```javascript
"pipelineOptions": [
   { "name": "dryRun", "value": "false"}, // flag which tells job if import phase should be executed against targetAgentUrl (dryRun=false) or logged into console (dryRun=true) - useful for testing
   { "name": "targetAgentUrl", "value": "http://localhost:8081"}, // target agent root url
   { "name": "targetAgent", "value": "ELASTICSEARCH"}, // type of target agent - used to determine correct set of converters
   { "name": "rowsPerSplit", "value": "100"} // rows per split processed by worker. Default is '100' which means that import batch will contain 100 import items
]
```

> You can configure migration globaly for agent by setting system property for java process - namely: -DmigrationTargetAgentUrl, -DmigrationTargetAgent. Settings will by overriden by pipeline options provided via json configuration.

## ImportPipelineOptions
For now there are no additional properties inside import pipeline options