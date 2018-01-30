# Anonymize [anonymize]
* fields [array]
* algorithm
* key

# Examples
```hokon
{  
  anonymize: {  
    config: {  
      fields: ["checksum"],
      algorithm: "MD5",
      key: "ThisIsMyHashingKey"
    }
  }
```
```hokon
{  
  anonymize: {  
    config: {  
      fields: ["checksum"],
      algorithm: "SHA1",
      key: "ThisIsMyHashingKey"
    }
  }
}
```