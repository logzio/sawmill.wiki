# Add Tag [addTag]
This processor allows you to add tags to a document, it supports [templates](https://github.com/logzio/sawmill/wiki/Sawmill-Pipeline#templates).
* tags - array of tags to add, i.e. tags: ["tag1","tag2"]

### Example
```hocon
{
  "steps": [
    {
      "addTag": {
        "config": {
          "tags": [
            "logzio_Tag"
          ]
        }
      }
    }
  ]
}
```