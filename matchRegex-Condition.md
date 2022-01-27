# matchRegex
The condition works on string fields only.
* field
* regex
* caseInsensitive - default false (optional)
* matchPartOfValue - default true (optional)

### Examples
```hocon
{
  "steps": [
    {
      "if": {
        "condition": {
          "matchRegex": {
            "field": "field_name",
            "regex": "^value",
            "caseInsensitive":"true",
            "matchPartOfValue":"true"
          }
        }
      }
    },
    "then": [
      {
        <processor or statement>
      }
    ]
  ]
}
```