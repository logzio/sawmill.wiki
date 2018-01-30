# Substitue [gsub]
* field
* pattern
* replacement

### Examples:
```hokon
{  
  gsub:{  
    config:{  
      field:"kv",
      pattern:"dst-xlated ip",
      replacement:"dst-xlated_ip"
    }
  }
}
```
```hokon
{  
  gsub:{  
    config:{  
      field:"parsed_json_key",
      pattern:"[\\s/\\\\?#-\\.]",
      replacement:"_"
    }
  }
}
```