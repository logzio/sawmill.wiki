# matchRegex
The condition works on string fields only.
* field
* regex
* caseInsensitive - default false (optional)
* matchPartOfValue - default true (optional)

### Examples
```hocon
{  
  matchRegex: {  
    field: "syslog5424_proc"
    regex: "APP"
    caseInsensitive: true
    matchPartOfValue: true
  }
}
```
```hocon
{  
  matchRegex: {  
    field: "message"
    regex: "^\\{"
  }
}
```