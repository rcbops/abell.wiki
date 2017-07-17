### Creating an asset 
Sending a dictionary with the following parameters will create an asset of the given type in abell. Each asset must contain an arbitrary owner, cloud, and unique abell_id. 

**NOTE**: The asset type for the provided asset must already be created.

###### Parameters:
```
{"type": "asset_type",    # (r) Asset type must already exist
"owner": "owner",         # (r) Arbitrary owner, helpful for grouping large sets of assets across types
"cloud": "dfw_dc",        # (r) Arbitrary "cloud", helpful for grouping assets in a single project or datacenter
"abell_id": "unique_id",  # (r) Unique id across ALL assets in abell
"key1": "value1"}         # (o) Any set of managed or unmanged key value pairs listed in the asset_type object
```
###### Options:
By appending "create_keys=true" to the end of the POST call, you can have abell automatically add managed keys into the asset_type object. This is useful for importing large amounts of TRUSTED data. Instead of manually creating each tracked key in the asset_type object, simply run this POST and the asset_type will be updated with the new keys.
```
curl -X POST http://<abell_ip:5000>/api/v1/asset?create_keys=true \
  -H 'content-type: application/json' \
  -d '{"type": "server", "owner": "rax", "cloud": "rax_dfw", "abell_id": "rax.dfw.1", "NEW_KEY": "value"}
```
In the above example, NEW_KEY will now be a managed key for asset type server.

###### Example:
```
curl -X POST http://<abell_ip:5000>/api/v1/asset \
  -H 'content-type: application/json' \
  -d '{"type": "server", "owner": "rax", "cloud": "rax_dfw", "abell_id": "rax.dfw.1"}
```

###### Returns:
```
{
  "code": 200,
  "details": {
    "info": "asset with abell_id: 3 created"
  },
  "payload": null
}
```
----------------------
### Querying an asset
The GET call will return an array of asset dictionaries matching the provided filter parameters.

###### Parameters:
```
# Filter uses arguments in the URL
.../api/v1/asset?type=server&key1=value1&key2=value2&...
```
###### Example:
```
curl -X GET 'http://<abell_ip:5000>/api/v1/asset?type=server&owner=rax' \
  -H 'content-type: application/json'
```

###### Returns:
```
{
  "code": 200,
  "details": {
    "query_params": {
      "owner": "rax",
      "type": "server"
    }
  },
  "payload": [
    {
      "owner": "rax",
      "type": "server",
      "patches": "None",
      "abell_id": "1",
      "notes": "None",
      "cloud": "rax_dfw"
    }
  ]
}
```
###### Options:
An array with specified_keys can be passed into the call which will return only those specified keys for the provided filter. This is useful when you only need a few keys from a very large object.
```
...api/v1/asset?type=server&specified_keys=[owner,abell_id]
# Will return all matching assets, but containing only their owner and abell_id
```
----------------------
### Updating assets
This request will update the values for the assets matching the provided filter.

**NOTE** By default, this will operate on ONE EXISTING matching asset. If more than one asset match the filter, the request will return an error. If you would like to update multiple assets you can add the 'update_multiple_assets' option. 
**NOTE** If there are no assets matching the provided update filter, you can elect to create a new asset by including the 'create_new_asset' flag. Type, owner, cloud and abell_id are still required to create an asset through this method. 

###### Parameters:
```
{"filter":                    # (r) Filter dict to match assets
     {"type": "asset_type",   # (r) Asset type must be a value in the filter
      "abell_id":"5"},        # (o) Key/value pairs to match desired assets
 "update":                    # (r) Dict containing the updates to be made to the asset
     {"key1": "new_value",    # (o) Value to be updated (must have authorization to adjust value)  
      "key2": "new_value}
}
```

###### Example:
This call will change the patch version to '57483' for the matched asset.
```
curl -X PUT http://<abell_ip:5000>/api/v1/asset \
  -H 'content-type: application/json' \
  -d '{"filter": {"type": "server","abell_id": "5"}, "update": {"patches": "57483"}}'
```
###### Returns:
```
{
  "code": 200,
  "details": {
    "updated_keys": {
      "patches": "57483"
    },
    "message": "1 matched, 1 modified",
    "new_assets": null,
    "updated_asset_ids": [
      "5"
    ]
  },
  "payload": null
}
```
###### Options:
To update many assets matching the specified filter, include the update_multiple_assets flag
```
PUT ...api/v1/asset?update_multiple_assets=true
```
To CREATE new assets on the fly set the create_new_asset flag
```
PUT ...api/v1/asset?update_multiple_assets=true
```
----------------------
### Deleting asset
This will remove an asset from abell. All assets matched by the required filter will be removed.

###### Parameters:
```
{"filter":                    # (r) Filter dict to match assets
     {"type": "asset_type",   # (r) Asset type must be a value in the filter
	      "abell_id":"5"} # (o) Key/value pairs to match desired assets
}
```

###### Example:
```
curl -X DELETE 'http://<abell_ip:5000>/api/v1/asset' \
  -H 'content-type: application/json'
  -d '{"filter": {"type": "server", "abell_id":"5"}}'
```

###### Returns:
```
{
  "code": 200,
  "details": {
    "deleted_asset_ids": [
      "5"
    ],
    "message": null
  },
  "payload": null
}
```