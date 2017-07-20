The split/join node currently use `msg.parts` as a way of passing meta data about the various part pieces of a message so they may be joined again successfully later.

It has been pointed out that there are many clever things that could be done in between splitting and re-joining the messages, such as filtering unwanted parts, inserting extra parts, and letting other nodes either produce pre-split data (such as file in, tcp in, and potentially several more). As such it makes sense to document the existing parts object, and it's current expected usage, so that enhancements can be discussed and incorporated as required.

### Existing `msg.parts` object
The following sub-properties exists

name | type | mandatory | description
------------ | ------------- | ------------ | ------------
type | string | yes | Either  `string`, `buffer`, `array`, or  `object`
id | string | yes | unique id for this set of parts (for example based on original _msgid), to allow for interleaved messages to be rejoined.
index | number | yes | an index of the number of parts starting from 0
count | number | no | total number of parts in the set. Typically known for simple splits, unknown for most streams, though a count may be added to files once reading is complete.
ch | string/array | no | the data used to split/join the message. Either a String, for example `"\n"`, or an Array of bytes: `[1,2,3]`, `["0x0a","0x0d"]`. (Only present if the message was split using this value; not present for fixed-length splits).
key | string | no | the key used as the property name within the joined object. (Only present if object was split)
len | number | no | split length of array, string or buffer. (Only present if array, string or buffer was split into fixed lengths) 
parts | object | no | push down stack of previous parts objects to allow nested splits to be handled.


#### Current Join behaviour
The msg is currently considered complete if

 -  `msg.parts.index` >= `msg.parts.count` 
  - however if msg.parts.count == 0 or is undefined then no output is sent.
 -  `msg.complete` exists (is set to any value)
 -  after an optional timeout from the first part to arrive 

Having popped any pushed msg.parts.parts back up to msg.parts the completed `msg` is then output.

#### Discussion
What the current behaviour allows is that the join can be manipulated by changing msg.parts.count (or msg.complete) on any of the intermediate parts. For example the join can be ended early by saying it is now complete - or extra items inserted by just adding to the the count so the existing join doesn't complete.

However - while this makes sense for strings and objects - may need some thinking about for consequences for arrays as currently we try to preserve order in the array. So what does removing or inserting mean in this context - or rather what should the behaviour actually be.
 
### Proposal: optional list-like representation 
The `msg.parts` is adequate tool for doing list-like operations with a Node-RED flow.  For example, filtering messages in a message stream or inserting messages to a message stream is useful for handling messages with some relation.  However, changing message counts of a message stream needs sotring whole messages in the stream then changing `msg.parts.count` and `msg.parts.index`.  For short streams, this should never be a problem.  However, for long streams keeping and changing all messages in a message stream may raise problems such as increased memory usage or delay in messages.  

So as a optional representation of `msg.parts`,
we propose following linked list representation:

name | type | mandatory | description
------------ | ------------- | ------------ | ------------
next | string | yes | `msg.id` of next message

Either `parts.count` and `parts.index`, or `parts.next` can be used at the same time.
Insertion or deletion of messages with list-like representation can be implemented by keeping smaller number of messages.

Selection of old array-like representation or list-like representation should be selected by producer nodes. Conversion nodes betwee two prepresentations considered to be useful.