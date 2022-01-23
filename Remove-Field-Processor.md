# Remove Field [removeField]
This processor allows you to delete a single field(path) or an array of multiple fields.  It supports [templates](https://github.com/logzio/sawmill/wiki/Sawmill-Pipeline#templates). 
* path - (dotted path, i.e: a.b.c)
* fields - array of fields to remove, i.e. ["timestamp","message"]

### Examples
```hocon
{
  "steps": [
    {
      "removeField": {
        "config": {
          "path": "message"
        }
      }
    }
  ]
}
```
```hocon
{
  "steps": [
    {
      "removeField": {
        "config": {
          "fields": [
            "full_timestamp",
            "timestamp"
          ]
        }
      }
    }
  ]
}
```