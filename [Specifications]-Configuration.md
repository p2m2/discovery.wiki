# Configuration management

## With Json

```scala
 val config: String =
    """
        {
         "sources" : [{
           "id"       : "file_turtle",
           "file"     : "http://localhost:8080/animals_basic.ttl",
           "mimetype" : "text/turtle"
         }],
         "settings" : {
            "logLevel" : "off",
            "sizeBatchProcessing" : 100
          }
         }
        """.stripMargin
```

## Quick Configuration

### http file (rdf)

```scala
val config: String = ConfigurationBuilder.file("http://localhost:8080/animals_basic.ttl","text/turtle").toString
```
### local file (rdf)

```scala
val config: String = ConfigurationBuilder.file("local://animals_basic.ttl","text/turtle").toString
```

### mimetype

```
      "text/turtle",
      "text/n3",
      "text/rdf-xml",
```

### Sparql Endpoint

```scala
val config: String = ConfigurationBuilder.sparqlEndpoint("https://dbpedia.org/sparql/").toString
```

### Catalog

Catalog service use an index key to get information

```scala
val config: String = ConfigurationBuilder.catalog("dbpedia").toString
```

#### default index

- root on discovery project

```yam
debpedia:
  - 
```


### Federation

```scala
val config: String = ConfigurationBuilder.catalog("dbpedia")
                                         .file("local://animals_basic.ttl","text/turtle")
                                         .sparqlEndpoint("https://xxxxx.org/sparql/")
                                         .toString
```
### Settings

#### LogLevel

```scala
ConfigurationBuilder.setLogLevel("debug")
```

```scala
      case "debug" | "d" => LogLevel.DEBUG
      case "info" | "i" => LogLevel.INFO
      case "warn" | "w" => LogLevel.WARN
      case "error" | "e" => LogLevel.ERROR
      case "trace" | "t" => LogLevel.TRACE
      case "all" => LogLevel.ALL
      case "off" => LogLevel.OFF
```

#### sizeBatchProcessing

```scala
ConfigurationBuilder.setSizeBatchProcessing(10)
```

#### pageSize

```scala
ConfigurationBuilder.setPageSize(10)
```

## Use

```scala
SWDiscovery(config).something(h1)
```

```html
<script type="text/javascript" src="https://cdn.jsdelivr.net/gh/p2m2/discovery@develop/dist/discovery-web.min.js"> </script> 
<script>
      let config = SWConfigurationBuilder.sparqlEndpoint("https://peakforest.semantic-metabolomics.fr/sparql").toString

      let r = SWDiscovery(config)
                     .prefix("peak_class","https://metabohub.peakforest.org/ontology/class#")
                     .prefix("peak_prop","https://metabohub.peakforest.org/ontology/property#")
                     .root()
                      .something("i")
                        .setList(18,19,20)
                     .root()
                       .something("m1")
                         .isA("peak_class:Compound")
                         .datatype("rdfs:label","label1")
                         .isSubjectOf("peak_prop:InChIKey","inchikey1")
                           .bind("block1").subStr(0,"?i")
    </script>
```
```html
<script type="text/javascript" src="https://cdn.jsdelivr.net/gh/p2m2/discovery@nodejs_example_configuration_builder/dist/discovery-web.min.js"> </script> 
<script>

var turtleContent = `@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
                                            @prefix ns0: <http://www.some-ficticious-zoo.com/rdf#> .

                                            ns0:lion ns0:name "Lion" ;
                                                     ns0:species "Panthera leo" ;
                                                     ns0:class "Mammal" .
                                            ns0:tarantula
                                                ns0:name "Tarantula" ;
                                                ns0:species "Avicularia avicularia" ;
                                                ns0:class "Arachnid" .

                                            ns0:hippopotamus
                                                ns0:name "Hippopotamus" ;
                                                ns0:species "Hippopotamus amphibius" ;
                                                ns0:class "Mammal" .`;

  const configTurtleContent = SWDiscoveryConfiguration
                 .init()
                 .rdfContent(turtleContent)
                 .setPageSize(5)
                 .setSizeBatchProcessing(10)
                 .setLogLevel("debug")
                 .setCache(false)



 const results = SWDiscovery(configTurtleContent)
                               .prefix("ns0","http://www.some-ficticious-zoo.com/rdf#")
                               .something("h1")
                               .isSubjectOf("ns0:name")
                                .select("h1").commit().raw().then( (res) => { console.log(JSON.stringify(res)); } );


</script>
```