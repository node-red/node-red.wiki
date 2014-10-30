This page defines the features and design conventions that each output node should adhere to. The page is currently under development and changes to its contents are possible. Once the behaviour is agreed upon, these conventions are going to be migrated onto the Node-RED website for easy reference. Only the website reference should be used as a blueprint.

### Output nodes MUST:

* Produce a clearly and well defined behaviour that affects some externals outside Node-RED

### Output nodes SHOULD:
* Report errors using <code>node.warn()</code> or <code>node.error()</code> if the external systems are in an unexpected state/behaviour
* Clean up their state upon close <code>node.on("close", function() {}</code>

### Output nodes COULD:
* TBC