The split/join node currently use `msg.parts` as a way of passing meta data about the various part pieces of a message so they may be joined again successfully later.

It has been pointed out that there are many clever things that could be done in between splitting and re-joining the messages, such as filtering unwanted parts, inserting extra parts, and letting other nodes either produce pre-split data (such as file in, tcp in, and potentially several more). As such it makes sense to document the existing parts object, and it's current expected usage, so that enhancements can be discussed and incorporated as required.

### Existing `msg.parts` Object
The following sub-properties exists

name | type | mandatory | values
------------ | ------------- | ------------ | ------------
type | string | yes | string, buffer, array, object
index | number | yes | 
ch | string | yes | character used to join elements of string or buffer
id | string | yes | unique id for this set or parts
count | number | no | total number of part in the set (if known

