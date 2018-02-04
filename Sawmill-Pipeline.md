# Sawmill Pipeline
### Pipeline Language
Sawmill pipeline should be written with JSON or HOCON format.
All wiki examples are in HOCON format. [More info on HOCON here](https://github.com/lightbend/config/blob/master/HOCON.md){:target="_blank"}.

### Pipeline Structure
Sawmill pipeline is a list of the steps that should process on document.
The steps executes in regular order.
The pipeline step is a [processor](https://github.com/logzio/sawmill/wiki/Processors) or [if statement](https://github.com/logzio/sawmill/wiki/If-Statement-Operators). The list of steps can be finished with [stopOnFailure](https://github.com/logzio/sawmill/wiki/Additional-Commands) command.

```hocon
{
  steps: [
    {<processor or statement>}
    ...
    {<processor or statement>}
  ]
}
```
### Templates  
Templates is the ability to add data from other fields to a new field name or value.
* You can call the value of another field using "mustache" syntax EG: {{field_name}}
* Date template could be used to put the current date in a desired format

The example is how to add a field called "timestamp" with the previous values of the "date" and "time" fields, and the current year
```hocon
{
  addField: {
    config: {
      path: "timestamp"
      value: "{{date}} {{time}} {{#dateTemplate}}yyyy{{/dateTemplate}}"
    }
  }
}
```
