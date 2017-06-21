The split/join node currently use `msg.parts` as a way of passing meta data about the various part pieces of a message so they may be joined again successfully later.

It has been pointed out that there are many clever things that could be done in between splitting and re-joining the messages, such as filtering unwanted parts, inserting extra parts, and letting other nodes either produce pre-split data (such as file in, tcp in, and potentially several more). As such it makes sense to document the existing parts object, and it's current expected usage, so that enhancements can be discussed and incorporated as required.

### Existing `msg.parts` object
The following sub-properties exists

name | type | mandatory | description
------------ | ------------- | ------------ | ------------
type | string | yes | string, buffer, array, object
id | string | yes | unique id for this set or parts (for example based on original _msgid)
ch | string | yes | character used to join elements of string or buffer
index | number | yes | an index of the number of parts starting from 0
count | number | no | total number of part in the set (if known)
parts | object | no | push down stack of previous parts objects to allow nested splits to be handled.

#### Current Join behaviour
If a `msg` arrives with either `msg.parts.index` >= `msg.parts.count` OR `msg.complete` set to any value (or after a certain timeout) - then the join is considered finished and the joined msg object is output (having popped and pushed msg.parts.parts back up to msg.parts)