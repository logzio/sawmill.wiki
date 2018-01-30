# Geo IP [geoIp]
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