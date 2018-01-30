# Remove Field [removeField]
Supports "templates"
* path - (dotted path, i.e: a.b.c)
* fields - array of fields to remove, i.e. ["timestamp","message"]

### Examples:
```hokon
{  
  removeField:{  
    config:{  
      path:"Message"
    }
  }
}
```
```hokon
{  
  removeField:{  
    config:{  
      fields:[ "full_timestamp", "timestamp"]
    }
  }
}
```