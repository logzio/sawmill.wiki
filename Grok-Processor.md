## grok [grok]
* field
* patterns [array]
* overwrite [array] (optional)
* ignoreMissing [boolean default = true means that if the field is missing this is considered successful] (optional)

### Example:
```hocon
{
  grok: {
    config: {
      field: "message",
      patterns: ["T%{NUMBER:timestamp_hour}"],
      overwrite: [
        "message"
      ]
    }
  }
}
```