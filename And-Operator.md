# and [array]
```hocon
{
  "steps": [{
    "if": {
      "condition": {
        "and": [{
            <condition>
          },
          {
            <condition>
          }
        ]
      },
      "then": [
        {
          <processor or statement>
        }
      ]
    }
  }]
}
``` 