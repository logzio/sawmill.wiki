# If Statement
has following structure:
```hocon
{  
  if: {  
    condition: {  
      <condition or operator>
      },
      then: [{<processor>}, {<processor>}]
      else: [{<processor>}, {<processor>}]         
    }
  }
}
```
