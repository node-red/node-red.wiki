## Server
### Nodes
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



<a name="server-Node" href="#wiki=server-Node">#</a> RED.nodes.<b>Node</b>

All nodes extend this class. It handles the wiring between nodes and other things. It should not be instantiated directly, rather [RED.nodes.createNode](#server-createNode) should be used.

<a name="server-Node-send" href="#wiki=server-Node-send">#</a> node.<b>send</b>(<i>msg</i>)



<a name="server-Node-receive" href="#wiki=server-Node-receive">#</a> node.<b>receive</b>(<i>msg</i>)
  
<a name="server-Node-close" href="#wiki=server-Node-close">#</a> node.<b>close</b>()
  
<a name="server-Node-log" href="#wiki=server-Node-log">#</a> node.<b>log</b>(<i>msg</i>)
  
<a name="server-Node-warn" href="#wiki=server-Node-warn">#</a> node.<b>warn</b>(<i>msg</i>)
  
<a name="server-Node-error" href="#wiki=server-Node-error">#</a> node.<b>error</b>(<i>msg</i>)
  
<a name="server-createNode" href="#wiki=server-createNode">#</a> RED.nodes.<b>createNode</b>(<i>node</i>,<i>definition</i>)
  
<a name="server-registerType" href="#wiki=server-registerType">#</a> RED.nodes.<b>registerType</b>(<i>type</i>,<i>node</i>)
  
<a name="server-library-register" href="#wiki=server-library-register">#</a> RED.library.<b>register</b>(<i>type</i>)
