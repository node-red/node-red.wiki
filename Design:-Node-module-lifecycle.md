tldr; a node's runtime file (it's `.js` file) needs to have a way to provide a callback function the runtime can call when the node module is being removed

With the palette editor making it easier to add/remove nodes from the editor, a gap has been revealed in this structure. Specifically, there is no hook in there for when the runtime wants to remove the module. If it has created any http route handlers (for example), they will be left behind.

### Existing node runtime structure

Currently a node's runtime component is provided as a node.js module. This is loaded into the runtime using the standard `require` function.

The node module is expected to have the basic structure:

    module.exports = function(RED) {

    }

The function it exports is called by the runtime, passing in the `RED` object as a reference to the runtime api.

The function can optionally return a promise object that will resolve once the node module has been properly initialised. This is used if the node needs to take any asynchronous actions before it can decide if it's runtime dependencies are fully satisfied - for example, checking the presence of an external system.

    var when = require('when');
    module.exports = function(RED) {
        return when.promise(function(resolve,reject) {
            // initialise node module
            // eventually either call resolve() if all is good,
            // or call reject("my error message") if all is not good
        });
    }

---
### Proposed changes

Node modules need to be able to provide a function that will be called when the module is being removed from the runtime.

