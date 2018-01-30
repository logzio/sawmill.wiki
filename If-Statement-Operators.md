# If Statement
has following structure:
```hocon
{  
  if: {  
    condition: {  
      ...
      },
      then: [{...}, {...}]
      else: [{...}, {...}]         
    }
  }
}
```
There are 3 operations for **"if"** statement:
* ### and [array]
```hocon
{
  if: {
    condition: {
      and: [{...}, {...}]
    }
  }
}
``` 
* ### or [array]
```hocon
{
  if: {
    condition: {
      or: [{...}, {...}]
    }
  }
}
```
* ### not [array] 
```hocon
{
  if: {
    condition: {
      not: [{...}, {...}]
    }
  }
}
```