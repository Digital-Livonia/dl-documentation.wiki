## Directus Flow for transcoding

Transcoding Flow is started when file is upolad and:
- it is an image (Mime type includes "image")
- AND it shoud not be uploaded to RTI folder (defined by folder id)

### Flow condition filter
```
{
    "$trigger": {
        "payload": {
            "type": {
                "_starts_with": "image/"
            },
            "folder": {
                "_neq": "b4cad1cc-40b2-47b3-ad2c-6c8a3631b145"
            }
        }
    }
}
```