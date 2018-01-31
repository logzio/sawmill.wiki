# not [array] 
```hocon
{
  if: {
    condition: {
      not: [{<condition>}, {<condition>}]
    }
  }
}
```