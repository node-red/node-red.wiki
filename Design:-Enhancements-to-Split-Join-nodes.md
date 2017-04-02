The Split/Join node pair currently supports several modes and styles of operation.
The Split can handle Strings, Arrays, or Objects - and returns one msg for each split segment.

### Join Node

The Join node takes multiple messages and reassembles them into one.

The pair can work in automatic mode - where the join detects the relevant type and pieces of the split and rejoins them. 

In Manual mode it can join things in several ways
 - **a string** - created by joining the property of each message with the specified join character.
 - **an array**.
 - a **key/value object** - created by using a property of each message to determine the key under which the required value is stored. eg: joins a msg wth topic foo and payload 20 and topic bar and payload 40 to create {foo:20, bar:40} - Useful for joining simple measurement values eg from an MQTT topic space.
 - a **merged object** - created by merging the property of each message under a single object. eg: joins {temp:20}  and  {humidity:68}  into  {temp:20, humidity:68}

All of these either wait for 
 - a counted number of messages, or
 - a timeout, or
 - a msg containing a property `msg.complete`  
before triggering the send of the joined message.

### Proposal 1 - Accumulate object mode
Whilst broadly similar to the **merged object** mode, this would not wait for a count or timeout. It would instead send the accumulated object every time a new message arrives. This way the contents of an accumulated object can keep being updated (and sent) without the user having to resort to function nodes and context and so on.

For example a user wants to create the following object

```{
   "on": true,
   "bri": 200,
   "alert": "select"
}
```
from three different UI components - so a switch sends true/false - a slider sends a number 0-255 and a select box sends the "alert".

Using this new mode all three messages could be combined by the join node into the single object without having to resort to a function node and the use of context. Every time one of the inputs changes the complete updated object would be emitted.

In addition if a msg does arrive with a `msg.completed` property - then the accumulated msg is sent and then the object is reset. This is consistent with other modes.

### Proposal 2 - Accumulate name/value pairs mode
Similar in thinking to proposal 1, this should also be a sub mode of the **key/value** mode of operation - ie allow use of a msg property (like the topic) to create the properties - this would be even simpler than Proposal 1 above for use with UI nodes.

### Proposal 3 - Topic mode
Join messages based on the topic. It should be optional to join messages with the same topic, or to join only messages with different topics (diff mode). The count attribute defines how many messages are joined. 

In "same mode", the join node creates an array for each different topic. 
In "diff mode", a new msg with an already existing topic would overwrite the old message. 

A special message "reset" (topic or property) clears all queues. 

The result message should contain the whole received messages in the payload (in "same mode" as array in chronological order and in "diff mode" as object with the original msg topic as key).

Possible enhancements: 
filter duplicates: discard msg in "same mode" if the identical payload exists already.
age queue: discard oldest msg from the join queue after a certain time

For a more detailed description and sample implementation please see: [Join node idea](https://github.com/node-red/node-red/wiki/Dreambox:-node-red-ideas-2.0)


### Potential implementation
These could be implemented, 
 - either as stand alone modes of operation. IE Accumulate objects and Accumulate name/value pairs.
 - or as a sub mode of the exiting modes - for example by allowing a "special" use of a count of zero inputs to indicate "infinite" (ie send every time).


