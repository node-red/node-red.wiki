## Server
### [Nodes](API Server Nodes)
- [RED.nodes.Node](#server-Node) - the super class all Nodes extend.
  - [node.send(msg)](#server-Node-send)
  - [node.receive(msg)](#server-Node-receive)
  - [node.close](#server-Node-close)
  - [node.log(msg)](#server-Node-log)
  - [node.warn(msg)](#server-Node-warn)
  - [node.error(msg)](#server-Node-error)
- [RED.nodes.createNode(node,definition)](#server-createNode)
- [RED.nodes.registerType(type,node)](#server-registerType)
- [RED.library.register(type)](#server-library-register)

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
