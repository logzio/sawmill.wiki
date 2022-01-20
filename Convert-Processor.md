# Convert [convert] 
This processor will convert the format of a field or fields to a different type.  
Must provide exactly one of path or paths:
* path
* paths - a list of strings representing paths. (optional - either use path or paths depending on if you want to convert multiple values or one)
* type - one of [int,long,float,double,string,boolean]

### Examples
```hocon
{
  "steps": [
    {
      "convert": {
        "config": {
          "path": "ENV_VAR",
          "type": "string"
        }
      }
    }
  ]
}
```
```hocon
{
  "steps": [
    {
      "convert": {
        "config": {
          "path": [
            "json.account_uri",
            "json.exit_code",
            "json.group",
            "json.level",
            "json.message_id"
          ],
          "type": "string"
        }
      }
    }
  ]
}