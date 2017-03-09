/settings API returns only the following built-in fields by default.

http://nodered.jp/docs/api/admin/methods/get/settings/

A node can add their own settings to the above settings.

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

### Overwriting a node setting by settings.js
