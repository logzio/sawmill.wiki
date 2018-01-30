# Anonymize [anonymize]
* fields [array]
* algorithm - support "SHA256", "SHA1", "SHA384", "SHA512", "MD5"
* key

### Example
```HOCON
{  
  anonymize: {  
    config: {  
      fields: ["checksum"]
      algorithm: "MD5"
      key: "ThisIsMyHashingKey"
    }
  }
```