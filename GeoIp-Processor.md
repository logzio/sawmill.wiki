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

To use the GeoIP processor, users are required to download the MaxMind database from https://dev.maxmind.com/geoip/geoip2/geolite2/ and configure the GeoIP processor with the location of the downloaded file. 
That is done by providing a ```new GeoIpConfiguration("<path_to_mmdb>")``` to the ```Pipeline.Factory``` constructor. Pipeline creation will fail if the invalid or non-existing file was given. In case no ```GeoIpConfiguration``` was provided an exception will be thrown only during an attempt to create a ```GeoIpProcessor```.