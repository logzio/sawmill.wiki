# Doc Size Processor [docSize]

This processor writes the document size in bytes to a target field.

* targetField -  [docSize default] (optional)

```hocon
{
  "steps": [{
    "docSize": {
      "config": {
        "targetField": "log_size"
      }
    }
  }]
}}
```
