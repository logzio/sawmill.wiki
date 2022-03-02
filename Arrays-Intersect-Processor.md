# Arrays Intersect [arraysIntersect]
Using this processor you can add a field to the document, that will hold the intersection result of two other source fields holding arrays.
* <i>sourceFieldA</i> - the path to an existing field holding the first array (required)
* <i>sourceFieldB</i> - the path to an existing field holding the second array (required)
* <i>targetField</i> - the path to the field to add (required)

### Examples
```hocon
{
    "steps": [
        {
            "arraysIntersect": {
                "config": {
                    "sourceFieldA": "field_a",
                    "sourceFieldB": "field_b",
                    "targetField": "intersected_field"
                }
            }
        }
    ]
}
```
