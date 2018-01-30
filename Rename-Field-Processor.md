# Rename Field [rename]
* from - the field name to rename
* to - the new name of that field

### Example
```hocon
{  
  rename: {  
    config: {  
      from: "log"
      to: "message"
    }
  }
}
```