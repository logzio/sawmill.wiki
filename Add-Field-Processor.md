# Add Field [addField]
Can also be used to "replace" a field value - supports "templates"
* path (the path to the field to add, doted fqdn) (required)
* value (required)

### Example:
```hocon
{  
  addField: {  
    config: {  
       path: "timestamp"
       value: "{{Date}} {{time}}"
    }
  }
}
```