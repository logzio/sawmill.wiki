# DeDot [deDot]

This processor removes dots from field names.  By default, it replaces the dots with an "_"

* separator [default "_"]

```hocon
{
  "steps": [{
    "deDot": {
      "config": {
        "separator": "_"
      }
    }
  }]
}
```
