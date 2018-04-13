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
<details>
A device that runs a flow it is given. The flow is edited elsewhere and remotely pushed to the device (or hardcoded on the device).

 - don't want the overhead of the editor that isn't going to be used
 - supports http endpoints (just doesn't have full editor capability)

</details>

### Multi-user, single-tenet runtimes
<details>

 - A single hosted instance of the editor is backed by multiple runtimes - one per user or group of users
 - The user access the editor and the underlying api requests are proxied to the appropriate runtime
 - Authentication is handled at the proxy layer
 - API requests can be proxied unmodified (other than auth tokens)

</details>

### Multi-user, multi-tenet runtimes
<details>

 - A single hosted instance of the editor is backed by multiple runtimes.
 - The user access the editor and the underlying api requests are proxied to the appropriate runtime.
 - Each runtime may host flows of different users that should not see each other
 - The proxy layer provides a filtered view of the flow to ensure the editor only displays information available to the logged in user.

</details>

### Scaled
<details>
A node-red flow is edited in one place. When deployed, it gets sent to multiple runtimes to provide horizontal scaling.

 - Custom actions are added behind the deploy action
 - Serves up the editor without a local version of the runtime

</details>

### Distributed
<details>
A node-red flow is edited in one place. When deployed, it gets carved up and different parts are pushed to different runtimes, either local or remote.

 - Custom actions are added behind the deploy action
 - Serves up the editor without a local version of the runtime
</details>

### Repurposed Editor
<details>
The Node-RED editor is used for another system entirely that shares the same node/wire visualisation.
</details>

---

## Packaging

At the top level, we'll have N npm packages (names tbc)

 - `@node-red/runtime` - the core runtime of Node-RED
 - `@node-red/core-nodes` - the default set of nodes in the palette
 - `@node-red/editor` - the editor component
 - `node-red` - the existing package that pulls the above packages together and delivers *exactly* the same experience as it does today

### @node-red/runtime

### @node-red/core-nodes

Moving the core nodes into their own repository poses some challenges in how they get loaded.

#### Current core node load mechanism

1. In the current code, the runtime starts at the path identified by `settings.coreNodesDir` and scans for js/html file pairs. `coreNodesDir` defaults to the `nodes` directory of the node-red module. It also walks up the tree from this directory looking for `node_modules` directories to scan.

2. The scan of the core nodes happens before the scan for node modules - so the core nodes are guaranteed to appear first in the palette.

3. The files are loaded as part of the `node-red` module namespace and there are various hardcoded shortcuts taken with the `node-red` namespace.

4. A single message catalog is registered that covers all core nodes - rather than one-per node-set as is the requirement for nodes loaded from modules.

#### Changes needed

1. have a mechanism to prioritise loading of `@node-red/core-nodes` to ensure node ordering
2. handle the migration case where `node-red` disappears from the list of nodes - if the auto-reinstall option is enabled (such as in IBM Cloud), we really don't want this to trigger a re-install as we know the nodes are being provided elsewhere
3. Either:
    1. split up the message catalog to match the current file name scheme required of modules
    2. allow a node module to declare a single message catalog that is loaded for all nodes in the module
4. Many nodes expect their message catalog namespace to be `node-red`. Need to either handle this as a special case, or update all the nodes to the correct catalog. Even then, there are 3rd party nodes that will be using `node-red:common.*` messages that must not change.





### @node-red/editor

### node-red

## Code structure
 
This is an open question as to whether the git repository should also be split into four along the same lines, or if the release build process would create the four modules from the one repo. There are pros/cons to both.

If we stick with a mono-repo, [lerna](https://lernajs.io/) could be used to manage it - needs some more investigation.

## Discussion

<details>
(DCJ) - One of the main items to think about are the UI changes. In the distributed case how is the partitioning of flows done? What attribute says where a particular node should be run? Is it an attribute of a node? Or a group of nodes? or a Tab/Flow? Or should the/a new link node be the thing that distinctly separates parts and holds "location" information for anything it connect to?   
 
While distributed and scaled are similar, there is one possible distinction that should be highlighted. For the "simple" scaled case the entire flow is sent to multiple runtimes. Is this worth bringing out separately as this may not need any of these UI changes?

(KN) - Currently a runtime does not receive user information from editor.
In our past discussion, a runtime needs to receive the information from editor after splitting them.
We may also need to consider the case that both runtime and editor authenticate with different servers.

(MAB) - started a test project to demonstrate how to use npm install <folder> (npm 5.x) to set up symlinks in a mono-repo during development.  https://github.com/mblackstock/test-project.  Normal `npm install` uses published npm packages.  If you run the devInstall script, it sets up the symlinks to the local code in the repo.  More info in the README.

(JME) - I'd like to propose a slightly different structure of the npm packages for the editor/runtime split per ideas from @townlyn. We've discussed this lightly in calls but want to document here.

The current proposal in this design doc is to have 4 nodes: `runtime`, `core-nodes`, `editor`, and `node-red`. 

We've been having discussions at Particle around the idea of seeing this split as 5 packages: `runtime`, `admin-api`, `core-nodes`, `editor`, and `node-red`. This is because you can think about what currently is bundled together as the "runtime" as 2 separate things:
- The application that actually processes messages and runs flows, ongoing, in real time
- The admin API that allows for managing node and flow configuration

At Particle, we would likely want to run the message processing using _separate_ infrastructure than the admin API. The message-processing runtime should (be able to) run as a separate process, with some form of IPC between the runtime and the admin API. This would provide more flexibility in how one could deploy Node-RED, as well as create more control over scaling the different parts of the system.

We currently follow a similar pattern for our [webhooks system](https://docs.particle.io/guide/tools-and-features/webhooks/). Our REST API is a standalone app that allows for CRUD of webhooks. Separately we have a webhooks service that is responsible for actually queuing, sending and receiving the HTTP requests. The API and the webhooks service can communicate with one another, but functionally carry out distinct and separate responsibilities. This has served us very well in managing these two systems as their nature requires optimizing for different things in infrastructure-land (i.e. load-balancing inbound, synchronous requests to an API is quite different to managing queues of work in the background).

This approach of seeing the runtime as 2 separate components seems to align with the architecture diagram proposed in the "Roadmap to 1.0" slide deck:

![](https://i.imgur.com/WjxG0Cm.png)

What would y'all think of this proposal?
</details>
