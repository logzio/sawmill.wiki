# URL Decode Processor [urlDecode]
This processor allows you to add decode a url field.

* field - field to decode
* allFields [boolean default = false] (optinal)
* charset - [default = UTF-8] (optinal)


### Example
```hocon
{  
  urlDecode: {  
    config: {  
      field: message
    }
  }
}
```