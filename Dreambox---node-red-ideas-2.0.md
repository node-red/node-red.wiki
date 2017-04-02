### Trigger node enhancement: topic mode
Checkbox "topic mode": all trigger node functions are handled separately for each different topic. 
To reset all topic triggers "msg.resetall" must be send to the node.

Sample usage: multiple mqtt devices can use the same trigger (staircase light with multiple switches/lights).  

Sample implementation:  
`[
    {
        "id": "2a157eaf.f3ce12",
        "type": "function",
        "z": "81c3b40f.437c28",
        "name": "TopicTrigger",
        "func": "var timeout = 100 * 60000;\n\nvar timers = context.get(\"timers\")||[];\nvar tid = timers[msg.topic]||{};\nif (tid) {\n    clearTimeout(tid);\n} \ntid = setTimeout(function () {\n    node.send(msg);\n},timeout);  \ntimers[msg.topic] = tid;\ncontext.set(\"timers\",timers);\nreturn null;",
        "outputs": 1,
        "noerr": 0,
        "x": 858,
        "y": 465,
        "wires": [
            [
                "b4a1a80b.96f408"
            ]
        ]
    }
]`
  
***
### Colored wires -> wire based multi-layer
The idea is to have wires in different "colors". Each color stands for a separate layer. The wire layer allows to differentiate messages going through the same nodes. A colored layer extends the default layer (currently color grey?). Different colored wires on an output receive all output messages. If a colored wire is connected to the input of a node, but not on the output, msgs from this color are transferred to all existing output wires. All msgs must obtain a color attribute. All context functions do not consider the wire color.

A layer manager filters the layers by color, adds or deletes them.

Usage: this feature would allow easy reuse of nodes. Many change, split and switch nodes could be saved (and the maintenance to change all if needed).
Example: Multiple split nodes to deal with the result of a database query would become one. Multiple change nodes to prepare data.

***
### Node-red client
The node-red client should be installed on a client machine as separate program or maybe browser extension. The purpose of the client is to access the file system of the client, execute commands and so on. It has no gui (would be done via dashboard) and should be available on all node-red platforms, which would make the flow os independent. The client should have a node (or multiple) in node-red to represent its functionality. The client node should be able to address multiple client machines at once. The output msg must therefore contain the client id. The node should have the ability to send wol packages to the client. 

Usage: the node-red client would allow one to write node-red flows who act like client side programs.

***
### Node-red dashboard tree-view widget
The dashboard should also provide a tree-view widget.

***
### Delay node - set delay interval via msg attribute
The delay node should be able to delay a msg for an individual amount of time, set via a msg.property (msg.delayvalue = "30", msg.delayunit = "s"). This delay overrides the default delay in the settings of the node only for the specific msg. 