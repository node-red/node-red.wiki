Currently, Node-RED is a monolithic entity that has both the editor and runtime packaged in one place.

The plan is to break them up into their own discrete packages to provide some more flexibility in how they are used.

 - [Use Cases](#use-cases)
   - [Headless](#headless)
   - [Multi-user, single-tenet runtimes](#multi-user-single-tenet-runtimes)
   - [Multi-user, multi-tenet runtimes](#multi-user-multi-tenet-runtimes)
   - [Distributed](#distributed)
   - [Scaled](#scaled)
   - [Repurposed Editor](#repurposed-editor)
 - [Packaging](#packaging)
   - [node-red-core-runtime](#node-red-core-runtime)
   - [node-red-core-nodes](#node-red-core-nodes)
   - [node-red-core-editor](#node-red-core-editor)
   - [node-red](#node-red)
 - [Code structure](#code-structure)


 - Related pages
   - [Editor Runtime API](Editor-Runtime-API)
   - [Runtime Editor Comms protocol](Runtime-Editor-Comms-protocol)

## Use Cases

### Headless

A device that runs a flow it is given. The flow is edited elsewhere and remotely pushed to the device (or hardcoded on the device).

 - don't want the overhead of the editor that isn't going to be used
 - supports http endpoints (just doesn't have full editor capability)

### Multi-user, single-tenet runtimes

 - A single hosted instance of the editor is backed by multiple runtimes - one per user or group of users
 - The user access the editor and the underlying api requests are proxied to the appropriate runtime
 - Authentication is handled at the proxy layer
 - API requests can be proxied unmodified (other than auth tokens)

### Multi-user, multi-tenet runtimes

 - A single hosted instance of the editor is backed by multiple runtimes.
 - The user access the editor and the underlying api requests are proxied to the appropriate runtime.
 - Each runtime may host flows of different users that should not see each other
 - The proxy layer provides a filtered view of the flow to ensure the editor only displays information available to the logged in user.

### Scaled

A node-red flow is edited in one place. When deployed, it gets sent to multiple runtimes to provide horizontal scaling.

 - Custom actions are added behind the deploy action
 - Serves up the editor without a local version of the runtime

### Distributed

A node-red flow is edited in one place. When deployed, it gets carved up and different parts are pushed to different runtimes, either local or remote.

 - Custom actions are added behind the deploy action
 - Serves up the editor without a local version of the runtime


### Repurposed Editor

The Node-RED editor is used for another system entirely that shares the same node/wire visualisation.

## Packaging

At the top level, we'll have N npm packages (names tbc)

 - `node-red-core-runtime` - the core runtime of Node-RED
 - `node-red-core-nodes` - the default set of nodes in the palette
 - `node-red-core-editor` - the editor component
 - `node-red` - the existing package that pulls the above packages together and delivers *exactly* the same experience as it does today

### node-red-core-runtime

### node-red-core-nodes

### node-red-core-editor

### node-red

## Code structure
 
This is an open question as to whether the git repository should also be split into four along the same lines, or if the release build process would create the four modules from the one repo. There are pros/cons to both.

If we stick with a mono-repo, [lerna](https://lernajs.io/) could be used to manage it - needs some more investigation.

## Discussion

<details>
(DCJ) - One of the main items to think about are the UI changes. In the distributed case how is the partitioning of flows done? What attribute says where a particular node should be run? Is it an attribute of a node? Or a group of nodes? or a Tab/Flow? Or should the/a new link node be the thing that distinctly separates parts and holds "location" information for anything it connect to?   
 
While distributed and scaled are similar, there is one possible distinction that should be highlighted. For the "simple" scaled case the entire flow is sent to multiple runtimes. Is this worth bringing out separately as this may not need any of these UI changes?
</details>
