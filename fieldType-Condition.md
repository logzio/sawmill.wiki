# fieldType
* path
* type (One of the following: string,long, double, list, jsonObject)

### Examples
```hocon
{  
  fieldType: {  
    path: "metadata"
    type: "jsonObject"
  }
}
```
```hocon
{  
  fieldType: {  
    path: "err.body"
    type: "string"
  }
}
```
