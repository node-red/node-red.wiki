/settings API returns only the following built-in fields by default.

http://nodered.jp/docs/api/admin/methods/get/settings/

A node can add their own settings to be output with the above settings API.

### Adding a setting
To add a node setting, add settings object in registerType.
```
RED.nodes.registerType("tls-config", TLSConfig, {
  credentials: {
    certdata: {type:"text"},
    keydata: {type:"text"},
    cadata: {type:"text"}
  },
  settings: {
    tlsConfigDisableLocalFiles: {
      value: false,
      exportable: true
    }
  }
});
```
* setting name - This name must start with type name in a camel case. If the type name is "tls-config", setting name must start with tlsConfig (case sensitive).
* `value` - The value corresponding with the object name.
* `exportable` - Whether the value will be output or not.

If a node is disabled, /settings API does not show the node settings.

### Output example
```
{
  "httpNodeRoot":"/",
  "version":"0.16.2-git",
  "nodeSettings":{
    "tlsConfigDisableLocalFiles":false
  }
}
```

### Overwriting a node setting by settings.js
If a node setting is specified in settings.js also, a node setting specified in a node will be overwritten by the one in settings.js.
To overwrite it, specify a setting with the same name.
`tlsConfigDisableLocalFiles:false,`

The node settings in settings.js are not shown in the following cases.
* The setting is not defined in any node.
* A node setting sets false to exportable.
* A node is disabled.
