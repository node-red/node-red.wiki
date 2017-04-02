### Trigger node enhancement: topic mode, interval dynamic
Checkbox "topic mode": all trigger node functions are handled separately for each different topic. 

It should be possible to override the time interval and unit with msg properties (msg.timevalue, msg.timeunit) for the current msg.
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
### Delay node - set delay interval via msg attribute (same as trigger node)
The delay node should be able to delay a msg for an individual amount of time, set via a msg.property (msg.timevalue = "30", msg.timeunit = "s"). This delay overrides the default delay in the settings of the node only for the specific msg. 

***
### Advanced join node - join same/different topic
This node should join msgs based on the same or different topics. In same topic mode, it can discard msgs with duplicate payloads. It can check that the joined messages are on both sides of a defined limit (only with 2 msg count) - a hysteresis setting would complete this feature. Also there is a setting to accumulate the msgs and emit a result every time a new msg arrives or clearing the msg buffer after sending the result.   

A msg containing the property "reset" clears all buffers, the property "resettopic" clears only the buffer related to the msg topic.  

Sample implementation:   

`[
    {
        "id": "5daeabe2.a02b34",
        "type": "function",
        "z": "81c3b40f.437c28",
        "name": "AdvancedJoinV4",
        "func": "var countmsg = 2;           //how many items to join?\n//------------- same topic mode ---------------------\nvar nodublicates = false;   //only join if payload unequal existing payload\nvar limit;                  //only join if payloads are on both sides of the limit\nvar clearaftersend = true;  //clear queue after sending\n//------------ different topic mode ------------------\nvar diftopics = false;      //join only different topics\n\nvar inmsg = msg;\nvar outmsg = { \"topic\": inmsg.topic , \"payload\": \"\"};\nvar msgs = context.get(\"aggmsgs\")||{};\nvar topicmsgs = msgs[inmsg.topic]||[];\n\nif (typeof inmsg.reset != \"undefined\") {\n    msgs = {};\n    topicmsgs = [];\n}\nif (typeof inmsg.resettopic != \"undefined\") {\n    topicmsgs = [];\n}\n\nif (diftopics) {\n    if (topicmsgs.length > 0) {     //msg with same topic -> replace old msg\n        topicmsgs.shift();\n    }\n    topicmsgs.push(inmsg);\n    msgs[inmsg.topic] = topicmsgs;    \n    context.set(\"aggmsgs\",msgs);\n    if (Object.keys(msgs).length == countmsg) {\n        var aout = {};\n        outmsg.topic = \"\";\n        for (var tmsgs in msgs) {\n            if (msgs.hasOwnProperty(tmsgs)) {\n                aout[tmsgs] = msgs[tmsgs][0];\n                outmsg.topic += tmsgs + \"_\";\n            }\n        }\n        if (clearaftersend) {\n            context.set(\"aggmsgs\",undefined);\n        }\n        outmsg.topic = outmsg.topic.substr(0,String(outmsg.topic).length-1);\n        outmsg.payload = aout;\n        return outmsg;\n    } else\n        return null;\n} else {\n    if (topicmsgs.length > 0) {\n        if (nodublicates && topicmsgs[topicmsgs.length-1].payload == inmsg.payload)\n            return null;\n        if (typeof limit !== 'undefined' && countmsg == 2) {\n            if (!((topicmsgs[topicmsgs.length-1].payload <= limit && inmsg.payload >= limit) || (topicmsgs[topicmsgs.length-1].payload >= limit && inmsg.payload <= limit)))   \n                return null;\n        }\n    } \n    if (topicmsgs.length == countmsg){\n        topicmsgs.shift();\n    }\n    topicmsgs.push(inmsg);\n    outmsg.payload = topicmsgs;\n    \n    msgs[inmsg.topic] = topicmsgs;\n    context.set(\"aggmsgs\",msgs);\n    \n    if (topicmsgs.length == countmsg) {\n        if (clearaftersend) {\n            msgs[inmsg.topic] = undefined;\n            context.set(\"aggmsgs\",msgs);\n        }\n        return outmsg;\n    }\n    else\n        return null;\n}\n\n",
        "outputs": 1,
        "noerr": 0,
        "x": 1542,
        "y": 847,
        "wires": [
            [
                "3ff47c84.5e1424"
            ]
        ]
    }
]`

***
### Setting "Advanced user" for node-red
To keep the gui and the nodes beginner friendly, a setting "Advanced user" should hide/show the advanced functions of the nodes / gui.