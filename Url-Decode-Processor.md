# URL Decode Processor [urlDecode]
This processor allows you to add decode a url field.

* field
* allFields [boolean default = false] (optional)
* charset [default = UTF-8] (optional)


### Example
```hocon
{
  "steps": [{
    "urlDecode": {
      "config": {
        "field":"message"
      }
    }
  }]
}
```