# and [array]
```hocon
{
  "steps": [{
    "if": {
      "condition": {
        "and": [{
            <condition>
          }],
           "and":[
          {
            <condition>
          }
        ]
      }
    },
    "then": [
      {
        <processor or statement>
      }
    ]
  }]
}
``` 