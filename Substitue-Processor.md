# Substitue [gsub]


This processor allows you to search a field for a value based on a regex and then replace it with another value.

* field
* pattern
* replacement

### Examples

```
{
  "steps": [
    {
      "gsub": {
        "config": {
          "field": "kv",
          "pattern": "dst-xlated ip",
          "replacement": "dst-xlated_ip"
        }
      }
    }
  ]
}
```

```
{
  "steps": [
    {
      "gsub": {
        "config": {
          "field": "parsed_json_key",
          "pattern": "[\\s/\\\\?#-\\.]",
          "replacement": "_"
        }
      }
    }
  ]
}
```
```
{
  "steps": [
    {
      "gsub": {
        "config": {
          "field": "message",
          "pattren": "\\\\",
          "replacement": ""
        }
      }
    }
  ]
}
```
{
  "steps": [
    {
      "gsub": {
        "config": {
          "field": "message",
          "pattren": "(\\(|\\)|\\[|\\])",
          "replacement": ""
        }
      }
    }
  ]
}
```