# Geo IP [geoIp]
* sourceField
* targetField
* tagsOnSuccess [array] (optional)

### Example:
```hokon
{
  geoIp: {
    config: {
      sourceField: "ip",
      targetField: "geoip",
      tagsOnSuccess: [
        "geo-ip"
      ]
    }
  }
}
```