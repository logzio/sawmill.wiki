# exists
* field

### Example
```hocon
{
  "steps": [
    {
      "if": {
        "condition": {
          "exists": {
            "field": "field_name"
          }
        },
        "then": [
          {
            "<processoror statement>"
          }
        ]
      }
    }
  ]
}
}
```