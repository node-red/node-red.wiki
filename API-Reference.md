**This is a work-in-progress that is out of date - do not use!**

## Server
### Nodes
- [RED.nodes.Node](#server-Node) - the super class all Nodes extend.
  - [node.send(msg)](#server-Node-send)
  - ['input' event](#server-Node-input)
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

### Events
 - [RED.events](#server-events)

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

***

<a name="server-Node" href="#wiki-server-Node">#</a> RED.nodes.<b>Node</b>

All nodes extend this class. It handles the wiring between nodes and other things. It should not be instantiated directly, rather [RED.nodes.createNode](#server-createNode) should be called from the
constructor of the sub-class.

The class defines the following functions/events:

<a name="server-Node-send" href="#wiki-server-Node-send">#</a> node.<b>send</b>(<i>msg</i>)

This function causes messages to be sent on to any nodes wired to this one. A node can have multiple outputs and each output can be wired to multiple nodes.

- If `msg` is undefined, no message is sent on.
- If `msg` is a single message, it is sent to all nodes wired to the first output.
- If `msg` is an array, each element of the array is passed to the corresponding output.
- If any of these elements is itself an array, each element of that array is sent to the connected nodes in order.

<a name="server-Node-input" href="#wiki-server-Node-input">#</a> '<b>input</b>' event

This event is emitted when the node receives an inbound message. The node should register a listener for this event in order to handle the message.

    this.on("input",function(msg) {
        var msg = {topic:this.topic,payload:this.payload};
        if (msg.payload == "") { msg.payload = Date.now(); }
        this.send(msg);
    });

<a name="server-Node-close" href="#wiki-server-Node-close">#</a> node.<b>close</b>()

This function is called when the node is being stopped, for example when a new flow configuration is deployed. This allows the node to release any resources, such as network connections, it has open.

For example, the `Inject` node clears the timer if one had been set:
    
    InjectNode.prototype.close = function() {
        if (this.interval_id != null) {
            clearInterval(this.interval_id);
        }
    }

<a name="server-Node-log" href="#wiki-server-Node-log">#</a> node.<b>log</b>(<i>msg</i>) 

<a name="server-Node-warn" href="#wiki-server-Node-warn">#</a> node.<b>warn</b>(<i>msg</i>)

<a name="server-Node-error" href="#wiki-server-Node-error">#</a> node.<b>error</b>(<i>msg</i>)

Three log level functions are provided for convenience. They format the log message with the time-stamp and ID of the node. If the `Debug` node is active, the log messages will appear in the debug sidebar.
  
<a name="server-createNode" href="#wiki-server-createNode">#</a> RED.nodes.<b>createNode</b>(<i>node</i>,<i>definition</i>)

This function should be the first thing called in a node's constructor function, passing in `this` and the node's definition object:

    function InjectNode(n) {
	RED.nodes.createNode(this,n);

<a name="server-registerType" href="#wiki-server-registerType">#</a> RED.nodes.<b>registerType</b>(<i>type</i>,<i>node</i>)

After defining a node's constructor, it needs to be registered with this function. This must be done immediately after the constructor and before any additional functions are added to its prototype, for example, if the node defines its own [close](#server-Node-close) function.

    function InjectNode(n) {
        ...
        ...
    }
    RED.nodes.registerType("inject",InjectNode);


<a name="server-library-register" href="#wiki-server-library-register">#</a> RED.library.<b>register</b>(<i>type</i>)

***
<a name="server-events" href="#wiki-server-library-register">#</a> RED.<b>events</b>

`RED.events` is an instance of [EventEmitter](http://nodejs.org/api/events.html#events_class_events_eventemitter). It emits the following events:

Event          | Description
---------------|------------
nodes-loaded   | Fired when all of the node definitions have been loaded
nodes-starting | Fired before the flow nodes are created
nodes-started  | Fired once the flow nodes have been created
nodes-stopping | Fired when the flow nodes are about to be stopped
nodes-stopped  | Fired once the flow nodes have stopped

    var events = require("../../red/red");
    events.on("nodes-started",function() {
        console.log("All nodes have started");
    })

