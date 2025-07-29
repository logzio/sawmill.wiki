# LowerCase [lowerCase]
This processor will lowercase all the values in a field. 
* field

### Example
```hocon
{
  "steps": [{
    "lowerCase": {
      "config": {
        "fields": ["level", "username"]
      }
    }
  }]
}
```