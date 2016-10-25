### *THIS SECTION IS REFERRING TO AN [EXPERIMENTAL FORK](https://github.com/TJKoury/node-red/tree/cluster)*

***

##Multi-Process Model

The multi-process version of Node-RED starts the admin server, interface, and API on the Master process, then spawns Workers that run the flows independently of the Master process.

Communication from the Worker processes to the Master is handled via IPC.

##Files
| File | Description |
|:-----|:------------|
|clusterRED.js| In charge of general process management.  Returns a 'clusterRED' object.  Has methods to initialize master and Worker processes, spawn and kill new processes, provide status on child processes. |
|red.js| Controls instantiation of admin server, api , core admin UI, and static server.|
|red/runtime/events.js| Modification to the runtime event bus.  Sends messages from Worker to Master, which are then broadcast to all other Workers.  Messages from master are [marked](https://github.com/TJKoury/node-red/blob/cluster/clusterRED.js#L134) so as not to cause a rebroadcast cascade.|
|red/api/comms.js| Enables websocket comms bus if on Master process.|
|red/api/index.js| Enables api if on Master process.|
|red/red.js| Initializes the runtime and launches the adminApp, nodeApp, and assigns the server property to the adminApp server if the process is Master.|
|red/runtime/index.js|Enables logging for the Master process, sends messages that go across the runtime comm bus to the Master process for distribution.|
|red/runtime/nodes/Node.js| Intercepts messages from nodes that are running on the Master and redirects to a Worker based on a [round-robin](https://github.com/TJKoury/node-red/blob/cluster/clusterRED.js#L88)|
|red/runtime/nodes/flows/index.js| Restart Workers after flow modification.  Brute force method ensures no lingering issues with long-running processes, bound ports, etc., but does open up the possibility of broken pipes when writing to files / sending data / etc.|
|red/runtime/storage/localfilesystem.js|Modified to only allow Master to log.|
|settings.js|Modified to expose the cluster module in function nodes, also provides the default setting for number of Workers.|
##Issues
- [ ] **Clustering Admin Interface**.  To make it practical to keep the default behavior of using the admin httpServer as the primary interface for http / websocket nodes, the entire admin interface must be used in cluster mode.  Running a server on the master process restricts the amount of data that can be serialized/deserialized in IPC as multiple workers are handling the requests that originate and end in the master process.  **However**, running the admin interface in worker threads also poses it's own problems.  As any worker process might be the one that a web client connects to, all messages headed to the browser must be serialized and sent to all workers.  This will cause a massive increase (n * workers -1) in the amount of data handled to inform the admin interface, from node registry events to node status events, debugging, etc.
- [ ] **Modified nodes**.  As nodes are capable of binding ports, listening to file-system events, spawning other processes, etc., simply clustering by forking can lead to serious issues.  There appear to be two options: modifying the nodes to play nice, or build in strict limitations on what nodes can do.  

- [ ] **Config node capabilities**.  Currently, config nodes (and certain nodes like TCP) are allowed to bind ports, meaning that if flows are loaded equally in the Master and child processes, the Master process will listen on that port, and then block the port from being [bound specifically to distribute incoming to Workers](https://github.com/nodejs/node/blob/master/lib/cluster.js#L116).  Some nodes might be run only in the Master (inject) and [serve events to Workers based on a round-robin](https://github.com/TJKoury/node-red/blob/cluster/clusterRED.js#L88).  Limiting config nodes to run only on Worker processes, then moving any code that could cause issues into a config node, could be a standardization solution to this issue.
- [ ] **Static server**. Run single-processed on Master, or instantiate new static path on each clustered http-server instance?  Does this option reside in the http-server config node menu, along with a static path?



##General Notes

 - Using the Cluster module, instantiate the master process within which runs the main server instance with the admin interface.  The settings file defines how many processes to spawn, with a 'max' argument spinning up one process per logical core.  The master process listens for child death and respawns a set number of times as configured in the settings file.
 - Communication between the cluster master and child processes is handled by passing serialized JSON messages.  All messages are defined by originating node id designation, and multi-process enabled nodes listen to the message event from the cluster master on the local cluster and call the 'send' method on the enabled node, activating the flow at that point.
 - Individual nodes that are multi-process enabled have a drop-down to define multi-process behavior
   - Node can receive a message from the identical node on another process/machine and execute flow as if request originated with that node, by listening to the process 'message' event.
   - Node can debounce request based on timed input (ws heartbeat, timer input), making sure that at least one or no more than one signal is processed during the timer duration
   - Node can debounce request based on external event (file system change, system state change) with a minimum debounce interval (e.g., disregard all messages from node with id 814577ba.7eba88 and payload /tmp/test.txt within 50 ms of the last message meeting those criterion)