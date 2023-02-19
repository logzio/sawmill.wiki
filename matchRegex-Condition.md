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
              "field": "message",
              "regex": "Start RequestId|INIT_START|END RequestId|REPORT RequestId"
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