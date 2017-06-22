The split/join node currently use `msg.parts` as a way of passing meta data about the various part pieces of a message so they may be joined again successfully later.

It has been pointed out that there are many clever things that could be done in between splitting and re-joining the messages, such as filtering unwanted parts, inserting extra parts, and letting other nodes either produce pre-split data (such as file in, tcp in, and potentially several more). As such it makes sense to document the existing parts object, and it's current expected usage, so that enhancements can be discussed and incorporated as required.

### Existing `msg.parts` object
The following sub-properties exists

name | type | mandatory | description
------------ | ------------- | ------------ | ------------
type | string | yes | string, buffer, array, object
id | string | yes | unique id for this set of parts (for example based on original _msgid), to allow for interleaved messages to be rejoined.
ch | string | yes | character used to join elements of string or buffer, typically `"\n"` for strings and `""` for buffers, though longer strings and buffers can also be used.
index | number | yes | an index of the number of parts starting from 0
count | number | no | total number of part in the set. Typically known for simple splits, unknown for most streams, though a count may be added to files once reading is complete.
parts | object | no | push down stack of previous parts objects to allow nested splits to be handled.
key | string | no | the key used as the property name within the joined object. (Only present if object was split)
len | number | no | length of the original array. (Only present if array was split) - **to be clarified.... **

#### Current Join behaviour
The msg is currently considered complete if

 -  `msg.parts.index` >= `msg.parts.count` 
 -  `msg.complete` exists (is set to any value)
 -  after an optional timeout from the first part to arrive 

Having popped any pushed msg.parts.parts back up to msg.parts the completed `msg` is then output.