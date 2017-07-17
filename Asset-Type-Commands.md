### Creating an asset type
Sending a dictionary with the following parameters will create an asset type  in abell.
###### Parameters:
```
{"type": "asset_type",
"managed_keys": ["Key1", "Key2", ...],
"unmanaged_keys": ["Key3", ...]}
```

###### Example:
```
curl -X POST http://<abell_ip:5000>/api/v1/asset_type \
  -H 'content-type: application/json' \
  -d '{"type": "server", "managed_keys": ["version", "patches"], "unmanaged_keys": ["notes"]}'
```

###### Returns:
```
{
  "code": 200,
  "details": {
    "info": "Asset type server created"
  },
  "payload": null
}
```
----------------------
### Getting asset type info
This request will return all the fields for a given asset type.

###### Parameters:
```
type=asset_type
```

###### Example:
```
curl -X GET 'http://<abell_ip:5000>/api/v1/asset_type?type=server' \
  -H 'content-type: application/json'
```

###### Returns:
```
{
  "code": 200
  "payload": {
    "unmanaged_keys": [
      "notes"
    ],
    "managed_keys": [
      "version",
      "patches"
    ],
    "type": "server",
    "system_keys": [
      "abell_id",
      "owner",
      "cloud",
      "type"
    ]
  },
  "details": {}
}
```
----------------------
### Updating asset type fields
This request will add, remove or swap fields for for an asset type.

**NOTE**: This command will be mirrored for every asset of the provided type i.e. removing a key from either managed or unmanaged will delete that field in **all assets** of that type. The same goes for adding a new field, all existing assets will have the new field with the value "None".

###### Parameters:
```
{"type": "asset_type",            # Required
"remove_keys": ["Key1"],          # Optional
"managed_keys": ["Key2"],         # Optional
"unmanaged_keys": ["new_key"]}    # Optional
```

###### Example:
This call will remove the "version" key from all assets of type server, add the key value pair "os": "None" to all server assets and swap notes and patches in the server asset type
```
curl -X PUT http://<abell_ip:5000>/api/v1/asset_type \
  -H 'content-type: application/json' \
  -d '{"type": "server","remove_keys": ["version"], "managed_keys": ["os", "notes], "unmanaged_keys": ["patches"]
}'
```

###### Returns:
```
{
  "code": 200,
  "payload": null,
  "details": {
    "new_keys": ["os"],
    "removed_keys": [
      "version"
    ],
    "info": "Asset server updated"
  }
}
```
----------------------
### Delete asset type
This will remove an asset type from abell

**NOTE**: An asset type will only be removed if **ALL** assets of the given type are deleted from abell prior to this call.

###### Parameters:
```
type=asset_type
```

###### Example:
```
curl -X DELETE 'http://<abell_ip:5000>/api/v1/asset_type?type=server' \
  -H 'content-type: application/json'
```

###### Returns:
```
{
  "code": 200,
  "payload": null,
  "details": {
    "info": "Asset type server deleted"
  }
}
```