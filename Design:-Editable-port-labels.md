There are two types of port labels:

1. labels that the node definition provides
2. labels that the user provides


### Node defined labels

In a node definition, the new property `outputLabels` can be specified. (Note: `inputLabels` also exists and behaves in exactly the same way - for simplicity, we'll only talk about `outputLabels` from here-on).

`outputLabels` can be one of three things:

1. a static string - this will be used as the label for all outputs
2. an array of strings - each element in the array provides a label to the corresponding output
3. a function that takes a single argument to identify the index of the output a label should be returned for. The value of `this` within the function will be the node instance it is being called for. For example:

        outputLabels: function(i) { return this.id+" output #"+i;}


