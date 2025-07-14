#  or [array]
```hocon
{
  "steps": [
    {
      "if": {
        "condition": {
          "or": [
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