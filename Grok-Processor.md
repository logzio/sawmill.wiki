## grok [grok]
* field
* patterns [array]
* overwrite [array] (optional)
* ignoreMissing [boolean default = true means that if the field is missing this is considered successful] (optional)

### Examples:
```hocon
{
  grok: {
    config: {
      field: "@timestamp",
      patterns: ["T%{NUMBER:timestamp_hour}"]
    }
  }
}
```
```hokon
{  
  grok: {  
    config: {  
      field: "message",
      overwrite: [  
        "message"
      ],
      patterns: [  
        "(%{IPORHOST:client_ip}|-) %{USER:ident} %{USER:auth} \\[%{HTTPDATE:timestamp}\\] \\\"(?:%{WORD:verb} %{NOTSPACE:request}(?: HTTP/%{NUMBER:httpversion:float})?|%{DATA:rawrequest})\\\" %{NUMBER:response:int} (?:%{NUMBER:bytes:float}|-) B %{DATA:thread} %{NUMBER:response_time:float} ms %{DATA:servername} %{DATA:client_id:int}(\\;%{NOTSPACE})? %{DATA:device_id} %{DATA}"
      ]
    }
  }
}
```