# Additional Commands

### onSuccess [boolean]
The onSuccess command works if the processor parsed successfully. It allows performing further processing.

```hocon
{
  "steps": [{
  <processor or statement>,
    "onSuccess": [
      {
        <processor or statement>
      }
    ]
  }]
}
```

### onFailure [boolean]
The onFailure command works if the processor failed to parse. It allows performing further processing.

```hocon
{
  "steps": [{
  <processor or statement>,
    "onFailure": [
      {
        <processor or statement>
      }
    ]
  }]
}
```


### stopOnFailure [boolean]

* false - (default) The pipeline will continue through the steps even if there is a processor failure.
* true - The pipeline will stop processing at the first processor that has a failure.
```hocon
{  
  "steps":[  
    {<processor or statement>},
    {<processor or statement>},
    {<processor or statement>}
  ],
  "stopOnFailure":"true"
}
```
