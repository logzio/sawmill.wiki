# Key Value [kv]
This processor allows you to extract fields from a string which is in a key=value format.  You can specify different characters for the field split and value split to fit your log format. 
* field
* targetField
* includeKeys - [array] (optional - but recommended)
* excludeKeys - [array] (optional)
* trim (optional)
* trimKey (optional)
* valueSplit (optional - default is = )
* fieldSplit (optional - default is " ")
* allowDuplicateValues (optional = default false)
* prefix (optional)
* maxKeyLength integer (by default 40)

### Example
```hocon
{  
  kv: {  
    config: {  
      field: "cont_labels"
      targetField: "params"
      fieldSplit: " "
      valueSplit: ":"
      trim: "\""
    }
  }
}

```hocon
{

	"steps": [

		{

			"kv": {

				"config": {

					"field": "message",

					"fieldSplit": " ",

					"valueSplit": "=",

					"includeKeys": [
						"timestamp",
						"msg",
						"level"
					]

				}

			}

		}

	]

}
```