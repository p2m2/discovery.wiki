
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

#### HTTP File

```yml
DBPedia:
  - url: <http:...> or <local://>
  - auth:  #digest|basic
  - login : 
  - password:
  - mimetype: "text/turtle"
```

## Proxy Service