In order to add an asset to abell, there must be an entry for that asset's "type". An asset type entry holds information on what fields each asset will contain, along with who has access to them. Here is an example server asset type:

```
{
    "type": "server"
    "system_keys": [
      "cloud",
      "abell_id",
      "owner",
      "type"
    ],
    "managed_keys": [
      "patches",
      "os",
      "cabinet"
    ],
    "unmanaged_keys": [
      "notes",
      "arbitrary_field1"
    ],

  }
```
System Keys are variables that must be provided during asset creation and are hard coded into abell, every asset and asset type in abell will have these keys. These fields are mainly for abell to logically map and track each asset, they cannot currently be changed.

Managed and Unmanaged keys are for the abell admin to define, and can be updated and deleted at any time. The idea is that managed keys are fields that don't often change and are only updated by very trustworthy sources, like the asset themselves or auditing automation. On the other hand, unmanaged keys are for the various users of abell who would like to store arbitrary key values specific to each asset. Things like notes or tags for external automation to key off of.
