# fieldType
* path
* type (One of the following: string,long, double, list, jsonObject)

### Examples
```hocon
{
  "steps": [
    {
      "if": {
        "condition": {
          "fieldType": {
            "path": "field_name",
            "type":"type"
          }
        },
        "then": [
          {
            <processor or statement>
          }
        ]
      }
    }
  ]
}
```