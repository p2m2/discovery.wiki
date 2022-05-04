
## Catalog

discovery.catalog("http://<somthing.yml>")

### YAML Definition

#### SPARQL Endpoint

```yml
SPARQLNameIdentifier:
  - url: <http:...>
  - auth:  #digest|basic
  - login : 
  - password:
  - method: "POST"
  - mimetype: "application/sparql-query"
```

#### HTTP/Local File

```yml
FileId:
  - url: <http:...> or <local://>
  - auth:  #digest|basic
  - login : 
  - password:
  - mimetype: "text/turtle"
```

## Discovery usage

### set
```scala
SWDiscoveryConfiguration.init()
                        .catalog("http://<something.yml>") // or .catalog("local://<something.yml>")
                        .sparqlEndpoint("SPARQLNameIdentifier")
                        .file("FileId")
```