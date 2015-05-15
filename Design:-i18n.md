# Internationalization

We are using the [i18next](http://i18next.com/) library for NLS support in both the runtime and editor.

### Core Message Catalogs

| Component | Namespace  | Location                                             |
|-----------|------------|------------------------------------------------------|
| Runtime   | `runtime`  | `node-red/locales/__lang__/runtime.json`             |
| Editor    | `editor`   | `node-red/locales/__lang__/editor.json`              |
| Core nodes| `node-red` | `node-red/nodes/core/locales/__lang__/messages.json` |


### Node Modules Catalogs

A node module provides message catalogs on a per-node-set basis. Given a node-set identified in package.json as:

    "node-red": {
        "myNode": "lib/my-node.js"
    }

The following message catalogs may exist:

    lib/locales/__lang__/my-node.json
    lib/locales/__lang__/my-node.html

**NB**: the locales directory is relative to the node's `.js` file.

The `.json` file is the message catalog for both runtime and editor.

The `.html` file contains the localized node help content. The help content in the top-level `.html` file _may_ identify what language it provides using a `data-lang` attribute: (`en-US` assumed if not set).

    <script type="text/x-red" data-help-name="foo" data-lang="en-US">
        <p>A foo node</p>
    </script>

The catalog for a node-set is added under the namespace `<module>/<set>`.

## Loading catalogs in the editor

**All of this is subject to change - need to figure out how best for the editor to express what language it wants the catalogs in**

A node's localized help will automatically get included with the existing methods to retrieve the node's editor configuration.

For message catalogs, a new api end-point is added:

    /locales/__namespace__

For example:

    /locales/node-red

will load the catalog for all core nodes.

    /locales/node-red-contrib-twilio/twilio

will load the catalog for the `node-red-contrib-twilio/twilio` node set.

## Using i18n for messages

### Runtime

A new module is provided, `red/i18n` as a wrapper to the external `i18next` module. In the majority of cases within the runtime, the messages are used within calls to `log.log/warn/...`. As a convenience, `log._()` is provided as a wrapper to the `i18next.t` function.

    var log = require("red/log.js");
    // log._ is provided as a wrapper to i18next.t

    // Retrieve the value of the message `runtime.version`
    log.info(log._("runtime.version"));

    // Retrieve the value of the message `example.insert" with a named insert
    //   "example.insert" : "I have a value of __myValue__"
    log.info(log._("example.insert",{myValue: 123});

See the documentation for `i18next.t` for more examples around plural handling etc.

#### Nodes

Nodes are passed a reference to the `RED` object as part of the standard node module interface. Within that object, `RED._()` can be used to retrieve messages. The function they are provided is pre-scoped to the node's own namespace so they don't have to worry about providing it with each message.

### Editor

`RED._()` is provided for core editor code.

Any html element can set a `data-i18n` attribute, as documented [here](http://i18next.com/pages/doc_jquery.html). *NB*: `$(element).i18n()` must be called after `element` is added to the DOM in order for these attributes to be parsed.

#### Nodes

As well as the `data-i18n` attribute for html elements, all node definition functions (`oneditprepare` etc) can use `this._()` to retrieve messages, pre-scoped to the node's namespace.

## Progress

Please update this table to indicate which files have been updated for i18n ("done"). Also, update to
indicate which files you are planning to tackle so we don't duplicate effort.

| File                                     | Who/Progress |
|------------------------------------------|--------------|
|editor/js/comms.js                        |              |
|editor/js/history.js                      |              |
|editor/js/i18n.js                         |              |
|editor/js/main.js                         |              |
|editor/js/nodes.js                        |              |
|editor/js/settings.js                     |              |
|editor/js/ui/clipboard.js                 |              |
|editor/js/ui/deploy.js                    |              |
|editor/js/ui/editor.js                    |              |
|editor/js/ui/keyboard.js                  |              |
|editor/js/ui/library.js                   |              |
|editor/js/ui/menu.js                      |              |
|editor/js/ui/notifications.js             |              |
|editor/js/ui/palette.js                   |              |
|editor/js/ui/sidebar.js                   |              |
|editor/js/ui/state.js                     |              |
|editor/js/ui/subflow.js                   |              |
|editor/js/ui/tab-config.js                |              |
|editor/js/ui/tab-info.js                  |              |
|editor/js/ui/tabs.js                      |              |
|editor/js/ui/touch/radialMenu.js          |              |
|editor/js/ui/view.js                      |              |
|editor/js/ui/workspaces.js                |              |
|editor/js/user.js                         |              |
|editor/js/validators.js                   |              |
|editor/templates/index.mst                |              |
|red.js                                    |              |
|red/api/auth/clients.js                   | done         |
|red/api/auth/index.js                     | done         |
|red/api/auth/permissions.js               | done         |
|red/api/auth/strategies.js                |              |
|red/api/auth/tokens.js                    | done         |
|red/api/auth/users.js                     | done         |
|red/api/flows.js                          | done         |
|red/api/index.js                          | done         |
|red/api/info.js                           | done         |
|red/api/library.js                        | done         |
|red/api/nodes.js                          | done         |
|red/api/theme.js                          | done         |
|red/api/ui.js                             | done         |
|red/comms.js                              | done         |
|red/events.js                             | done         |
|red/i18n.js                               | done         |
|red/log.js                                | done         |
|red/nodes/credentials.js                  | done         |
|red/nodes/Flow.js                         |              |
|red/nodes/flows.js                        | done         |
|red/nodes/index.js                        |              |
|red/nodes/Node.js                         | done         |
|red/nodes/registry/index.js               | done         |
|red/nodes/registry/loader.js              |              |
|red/nodes/registry/localfilesystem.js     |              |
|red/nodes/registry/registry.js            |              |
|red/red.js                                |              |
|red/server.js                             | done         |
|red/settings.js                           |              |
|red/storage/index.js                      |              |
|red/storage/localfilesystem.js            | done         |
|red/util.js                               | done         |
|nodes/core/analysis/72-sentiment.html     |              |
|nodes/core/analysis/72-sentiment.js       |              |
|nodes/core/core/20-inject.html            | done         |
|nodes/core/core/20-inject.js              | done         |
|nodes/core/core/25-catch.html             |              |
|nodes/core/core/25-catch.js               |              |
|nodes/core/core/33-link.html              |              |
|nodes/core/core/33-link.js                |              |
|nodes/core/core/58-debug.html             |              |
|nodes/core/core/58-debug.js               |              |
|nodes/core/core/75-exec.html              |              |
|nodes/core/core/75-exec.js                |              |
|nodes/core/core/80-function.html          |              |
|nodes/core/core/80-function.js            |              |
|nodes/core/core/80-template.html          |              |
|nodes/core/core/80-template.js            |              |
|nodes/core/core/89-delay.html             |              |
|nodes/core/core/89-delay.js               |              |
|nodes/core/core/89-trigger.html           |              |
|nodes/core/core/89-trigger.js             |              |
|nodes/core/core/90-comment.html           |              |
|nodes/core/core/90-comment.js             |              |
|nodes/core/core/98-unknown.html           |              |
|nodes/core/core/98-unknown.js             |              |
|nodes/core/hardware/35-arduino.html       |              |
|nodes/core/hardware/35-arduino.js         |              |
|nodes/core/hardware/36-rpi-gpio.html      |              |
|nodes/core/hardware/36-rpi-gpio.js        |              |
|nodes/core/io/10-mqtt.html                |              |
|nodes/core/io/10-mqtt.js                  |              |
|nodes/core/io/21-httpin.html              |              |
|nodes/core/io/21-httpin.js                |              |
|nodes/core/io/22-websocket.html           |              |
|nodes/core/io/22-websocket.js             |              |
|nodes/core/io/23-watch.html               |              |
|nodes/core/io/23-watch.js                 |              |
|nodes/core/io/25-serial.html              |              |
|nodes/core/io/25-serial.js                |              |
|nodes/core/io/31-tcpin.html               |              |
|nodes/core/io/31-tcpin.js                 |              |
|nodes/core/io/32-udp.html                 |              |
|nodes/core/io/32-udp.js                   |              |
|nodes/core/io/lib/mqttConnectionPool.js   |              |
|nodes/core/io/lib/mqtt.js                 |              |
|nodes/core/logic/10-switch.html           |              |
|nodes/core/logic/10-switch.js             |              |
|nodes/core/logic/15-change.html           |              |
|nodes/core/logic/15-change.js             |              |
|nodes/core/logic/16-range.html            |              |
|nodes/core/logic/16-range.js              |              |
|nodes/core/parsers/70-CSV.html            |              |
|nodes/core/parsers/70-CSV.js              |              |
|nodes/core/parsers/70-HTML.html           |              |
|nodes/core/parsers/70-HTML.js             |              |
|nodes/core/parsers/70-JSON.html           |              |
|nodes/core/parsers/70-JSON.js             |              |
|nodes/core/parsers/70-XML.html            |              |
|nodes/core/parsers/70-XML.js              |              |
|nodes/core/social/27-twitter.html         |              |
|nodes/core/social/27-twitter.js           |              |
|nodes/core/social/32-feedparse.html       |              |
|nodes/core/social/32-feedparse.js         |              |
|nodes/core/social/61-email.html           |              |
|nodes/core/social/61-email.js             |              |
|nodes/core/social/91-irc.html             |              |
|nodes/core/social/91-irc.js               |              |
|nodes/core/storage/28-tail.html           |              |
|nodes/core/storage/28-tail.js             |              |
|nodes/core/storage/50-file.html           |              |
|nodes/core/storage/50-file.js             |              |
|nodes/core/storage/65-redisout.html       |              |
|nodes/core/storage/65-redisout.js         |              |
|nodes/core/storage/66-mongodb.html        |              |
|nodes/core/storage/66-mongodb.js          |              |
