# Append List [appendList]
Supports "templates"
* path (the path to the field to add, doted fqdn)
* values - array of values to add, i.e. values: ["val1","val2"]

### Example:
```hokon
{  
  appendList:{  
    config:{  
      path:"geoip.coordinates",
      values:[  
        "{{geoip.longitude}}",
        "{{geoip.latitude}}"
      ]
    }
  }
}
```