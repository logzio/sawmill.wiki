# Additional Commands

### onSuccess [boolean]
The onSucess will work only if the <processor or statement> was successfully done. Then we'd like to add something more on top of that - we will use the onSucess Additional Commands.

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
The onFailure will work only if the <processor or statement> was unsuccessfully done. Then we'd like to add something more on top of that - we will use the onFailure Additional Commands.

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
