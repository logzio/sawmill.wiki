# AhoCorasick [ahoCorasick]
* field
* targetField
* inputWords []

# Example
```hocon
{  
  ahoCorasick: {  
    config: {  
      field: "message"
      targetField: "_logzio_regex_sig"
      inputWords: ["Exception", "exception"]
    }
  }
}