# in 
In condition is used to find a value in a field that is an array (like tags)
* path
* value

### Example
```hocon
{
    "steps": [
      {
        "if": {
          "condition": {
            "in": {
              "path": "field_name",
              "value": "value"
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