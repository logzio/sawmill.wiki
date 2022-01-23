# Add Field [addField]
Using this processor you can add a field to the document, this field can have data from other fields using the [Template](https://github.com/logzio/sawmill/wiki/Sawmill-Pipeline#templates) feature - in this case check that the fields [exists](https://github.com/logzio/sawmill/wiki/exists-Condition) first.  It can also be used to "replace" a field value or just as a new field with a static value.
* path (the path to the field to add, doted fqdn) (required)
* value (required)

### Log Sample
```hocon
{
"the_date": "20/6/2021",
"the_time": "17:34"
}
```

### Examples
```hocon
{
    "steps": [
        {
            "addField": {
                "config": {
                    "path": "field",
                    "value": "value"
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
            "if": {
                "condition": {
                    "and": [
                        {
                            "exists": {
                                "field": "Date"
                            }
                        },
                        {
                            "exists": {
                                "field": "time"
                            }
                        }
                    ]
                },
                "then": [
                    {
                        "addField": {
                            "config": {
                                "path": "timestamp",
                                "value": "{{Date}} {{time}}"
                            }
                        }
                    }
                ]
            }
        }
    ]
}
```