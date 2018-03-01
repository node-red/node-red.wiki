Currently, Node-RED is a monolithic entity that has both the editor and runtime packaged in one place.

The plan is to break them up into their own discrete packages that can be used separately.

## Use Cases

### Headless device

A device that runs a flow it is given. The flow is edited elsewhere and remotely pushed to the device (or hardcoded on the device).

 - don't want the overhead of the editor that isn't going to be used
 - supports http endpoints (just doesn't have full editor capability)

### Distributed Node-RED

A node-red flow is edited in one place. When deployed, it gets carved up and different parts are pushed to different runtimes, either local or remote.

 - Custom actions are added behind the deploy action
 - Serves up the editor without a local version of the runtime

### Scaled Node-RED

A node-red flow is edited in one place. When deployed, it gets sent to multiple runtimes to provide horizontal scaling.

 - Custom actions are added behind the deploy action
 - Serves up the editor without a local version of the runtime

### Node-RED Editor

The Node-RED editor is used for another system entirely that shares the same node/wire visualisation.

## How we're going to do it (to be revisited)

At the top level, we'll have four npm packages (names tbc)

 - `node-red-core-runtime` - the core runtime of Node-RED
 - `node-red-core-nodes` - the default set of nodes in the palette
 - `node-red-core-editor` - the editor component
 - `node-red` - the existing package that pulls the above three together, shakes them around, plumbs them together and delivers *exactly* the same experience as it does today (well, hopefully an even better one...)

This is an open question as to whether the git repository should also be split into four along the same lines, or if the release build process would create the four modules from the one repo. There are pros/cons to both.

## Discussion

(DCJ) - One of the main items to think about are the UI changes. In the distributed case how is the partitioning of flows done? What attribute says where a particular node should be run? Is it an attribute of a node? Or a group of nodes? or a Tab/Flow? Or should the/a new link node be the thing that distinctly separates parts and holds "location" information for anything it connect to?   
 
While distributed and scaled are similar, there is one possible distinction that should be highlighted. For the "simple" scaled case the entire flow is sent to multiple runtimes. Is this worth bringing out separately as this may not need any of these UI changes?

