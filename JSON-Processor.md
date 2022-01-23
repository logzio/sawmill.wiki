# Json [json]
This processor parses a JSON string into a JSON object.
* field
* targetField (optional)

### Example
```hocon
{
  "steps": [
    {
      "json": {
        "config": {
          "field": "message",
          "targetField": "params"
        }
      }
    }
  ]
}
```