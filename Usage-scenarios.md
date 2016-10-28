# Validate using ShEx compact syntax

```
shaclex -e ShEx --schemaFormat ShExC -s examples/shex/any.shex -d examples/shex/any.ttl
```

# Validate using SHACL (data & schemna together)

```
shaclex -e Shacl -d examples/shacl/any.ttl
```