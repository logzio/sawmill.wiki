# Geo IP [geoIp]
This processor enriches the document with geoIp data based on the [Max Mind](https://www.maxmind.com/en/geoip-demo) geoIp database. 
* sourceField
* targetField
* tagsOnSuccess [array] (optional)

### Example
```hocon
{
  geoIp: {
    config: {
      sourceField: "ip"
      targetField: "geoip"
      tagsOnSuccess: ["geo-ip"]
    }
  }
}
```