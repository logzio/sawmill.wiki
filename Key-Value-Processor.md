# Key Value [kv]
* field
* targetField
* includeKeys - [array] (optional - but recommended)
* excludeKeys - [array] (optional)
* trim (optional)
* trimKey (optional)
* valueSplit (optional - default is = )
* fieldSplit (optional - default is " ")
* allowDuplicateValues (optional = default false)
* prefix (optional)

### Example
```hocon
{  
  kv: {  
    config: {  
      field: "cont_labels"
      targetField: "params"
      fieldSplit: " "
      valueSplit: ":"
      trim: "\""
    }
  }
}
```