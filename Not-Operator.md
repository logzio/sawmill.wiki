# not [array] 
```hocon
{
  "steps": [
    {
      "if": {
        "condition": {
          "not": [
            {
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
    }
  ]
}
```