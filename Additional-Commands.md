# Additional Commands
### stopOnFailure [boolean]

* false - (default) The pipeline will continue through the steps even if there is a processor failure.
* true - The pipeline will stop processing at the first processor that has a failure.
```hocon
{  
  steps:[  
    {<processor or statement>},
    {<processor or statement>},
    {<processor or statement>}
  ],
  stopOnFailure:true
}
```
