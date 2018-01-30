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
      patterns: [
        "^%{WORD:log_level}  ?\\\\[%{TIMESTAMP_ISO8601:timestamp}\\\\] %{NOTSPACE:class}( %{NUMBER:error_code})? %{GREEDYDATA:message}"
      ],
      overwrite: [
        "message"
      ]
    }
  }
}
```