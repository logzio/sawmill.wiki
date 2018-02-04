# Json [json]
This processor parses a JSON string into a JSON object.
* field
* targetField (optional)

### Example
```hocon
{  
  json: {  
    config: {  
      field: "json"
      targetField: "params"
    }
  }
}
```