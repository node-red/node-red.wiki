## Server
### [Nodes](API-:-Server-:-Nodes)
- [RED.nodes.Node](API : Server : Nodes#Node) - the super class all Nodes extend.
  - [node.send(msg)](API : Server : Nodes#Node-send)
  - [node.receive(msg)](API : Server : Nodes#Node-receive)
  - [node.close](API : Server : Nodes#Node-close)
  - [node.log(msg)](API : Server : Nodes#Node-log)
  - [node.warn(msg)](API : Server : Nodes#Node-warn)
  - [node.error(msg)](API : Server : Nodes#Node-error)
- [RED.nodes.createNode(node,definition)](API : Server : Nodes#createNode)
- [RED.nodes.registerType(type,node)](API : Server : Nodes#registerType)
- [RED.library.register(type)](API : Server : Nodes#library-register)

### [Credentials](API/Server/Credentials)
- RED.nodes.addCredentials(id,credentials)
- RED.nodes.getCredentials(id)
- RED.nodes.deleteCredentials(id)

### [HTTP Server](API/Server/HTTP Server)
- RED.server.app - the Express instance serving the editor UI
- RED.server.server - the server instance

## Client

### [Nodes](API/Client/Nodes)
- RED.nodes.registerType(type,node)
- RED.library.create({})
- RED.nodes.eachNode(cb)
- RED.nodes.eachLink(cb)
- RED.nodes.eachConfig(cb)
- RED.nodes.node(id)

### [Validators](API/Client/Validators)
- RED.validators.number()
- RED.validators.regex(re)

### [UI](API/Client/UI)
- RED.view.redraw
- RED.view.dirty(dirty)
- RED.sidebar.addTab(title,content)
- RED.notify(msg,type)
