# Grok [grok]
This processor allows you to extract fields from a string field using GROK expressions which are made up of GROK patterns. You can find the build in grok patterns [here](http://elasticsearch-2.staging.us-east-1.internal.logz.io:9200/_cat/indices/kibana-logz-*?v&h=index&format=json).  You can learn about grok and test your expressions on [Grok Debugger](https://grokdebug.herokuapp.com/).
* field
* patterns [array]
* overwrite [array] (optional)
* ignoreMissing [boolean default = true means that if the field is missing this is considered successful] (optional)

### Examples
```hocon
{
  grok: {
    config: {
      field: "@timestamp"
      patterns: ["T%{NUMBER:timestamp_hour}"]
    }
  }
}
```
```hocon
{  
  grok: {  
    config: {  
      field: "message"
      overwrite: ["message"]
      patterns: [  
        "(%{IPORHOST:client_ip}|-) %{USER:ident} %{USER:auth} \\[%{HTTPDATE:timestamp}\\] \\\"(?:%{WORD:verb} %{NOTSPACE:request}(?: HTTP/%{NUMBER:httpversion:float})?|%{DATA:rawrequest})\\\" %{NUMBER:response:int} (?:%{NUMBER:bytes:float}|-) B %{DATA:thread} %{NUMBER:response_time:float} ms %{DATA:servername} %{DATA:client_id:int}(\\;%{NOTSPACE})? %{DATA:device_id} %{DATA}"
      ]
    }
  }
}
```