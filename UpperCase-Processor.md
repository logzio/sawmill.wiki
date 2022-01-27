# UpperCase [upperCase]
This processor will uppercase all the values in a field. 
* fields [array]

### Example:
```hocon
{
  "steps": [{
    "upperCase": {
      "config": {
        "fields": ["level", "username"]
      }
    }
  }]
}