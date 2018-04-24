***Do not treat this as a fully documented public api - it is a working document***

This is a snap-shot (March 2018) of the complete HTTP and WebSocket interface between the editor and runtime and how it maps to the internals of the runtime.

This has been done to help rationalise the internal mappings and help stabilise the api.


 - [HTTP/WS API](#external-api)
 - [How the HTTP API maps to runtime node api](#internal-api)

### External API

The Authentication and Runtime API parts are already documented as part of the public API.

All URLs are relative to `settings.httpAdminRoot`, which defaults to `/`.

<details>

| Authentication                             |                                                          | 
|--------------------------------------------|----------------------------------------------------------| 
| GET /auth/login                            | Get the active authentication scheme                     | 
| POST /auth/token                           | Exchange credentials for access token                    | 
| POST /auth/revoke                          | Revoke an access token                                   | 

| Runtime API                                |                                                          | 
|--------------------------------------------|----------------------------------------------------------| 
| GET /flows                                 | Get the active flow configuration                        | 
| POST /flows                                | Set the active flow configuration                        | 
| POST /flow                                 | Add a flow to the active configuration                   | 
| GET /flow/:id                              | Get an individual flow configuration                     | 
| PUT /flow/:id                              | Update an individual flow configuration                  | 
| DELETE /flow/:id                           | Delete an individual flow configuration                  | 
| GET /nodes                                 | Get a list of the installed nodes                        | 
| POST /nodes                                | Install a new node module                                | 
| GET /nodes/:module                         | Get a node module_s information                          | 
| PUT /nodes/:module                         | Enable/Disable a node module                             | 
| DELETE /nodes/:module                      | Remove a node module                                     | 
| GET /nodes/:module/:set                    | Get a node module set information                        | 
| PUT /nodes/:module/:set                    | Enable/Disable a node set                                | 

| Editor API                                 |                                                          | 
|--------------------------------------------|----------------------------------------------------------| 
| GET /                                      | Get the editor html                                      | 
| GET /red/*                                 | Get the main editor js/css/images                        | 
| GET /vendor/*                              | Get 3rd-party libraries used by the editor               | 
| GET /settings                              | Get the runtime settings                                 | 
| GET /settings/user                         | Get the user-specific settings                           | 
| POST /settings/user                        | Set the user-specific settings                           | 
| GET /settings/user/keys                    | Get the user_s ssh keys                                  | 
| GET /settings/user/keys/:id                | Get a public key                                         | 
| POST /settings/user/keys                   | Generate a new key pair                                  | 
| DELETE /settings/user/keys/:id             | Delete a key pair                                        | 
| GET /credentials/:type/:id                 | Get credentials for a given node                         | 
| GET /locales/nodes                         | Get message catalogs for all known nodes                 | 
| GET /locales/:module                       | Get message catalog for a specific node module           | 
| GET /theme/*                               | Get custom resources for the editorTheme                 | 
| GET /icons                                 | Get the list of all available node icons                 | 
| GET /icons/:module/:icon                   | Get a module-provided node icon                          | 
| GET /icons/:icon                           | Get a node icon from the core set                        | 

| Projects API                               |                                                          | 
|--------------------------------------------|----------------------------------------------------------| 
| GET /projects                              | List all projects                                        | 
| POST /projects                             | Create project                                           | 
| GET /projects/:id                          | Get project metadata                                     | 
| PUT /projects/:id                          | Update a project                                         | 
| DELETE /projects/:id                       | Delete project                                           | 
| GET /projects/:id/status                   | Get project status - files, commit counts, branch info   | 
| GET /projects/:id/files                    | Project file listing                                     | 
| GET /projects/:id/files/:treeish/*         | Get file content in a given tree (index/stage)           | 
| DELETE /projects/:id/files/_/*             | Revert a file (delete from the stage tree)               | 
| POST /projects/:id/stage/*                 | Stage a file                                             | 
| POST /projects/:id/stage                   | Stage multiple files                                     | 
| POST /projects/:id/commit                  | Commit changes                                           | 
| DELETE /projects/:id/stage/*               | Unstage a file                                           | 
| DELETE /projects/:id/stage                 | Unstage multiple files                                   | 
| GET /projects/:id/diff/:type/*             | Get a file diff                                          | 
| GET /projects/:id/commits                  | Get a list of commits                                    | 
| GET /projects/:id/commits/:sha             | Get an individual commit details                         | 
| POST /projects/:id/push/?*                 | Push local commits to remote                             | 
| POST /projects/:id/pull/?*                 | Pull remote commits                                      | 
| DELETE /projects/:id/merge                 | Abort an ongoing merge                                   | 
| POST /projects/:id/resolve/*               | Resolve a merge                                          | 
| GET /projects/:id/branches                 | Get a list of local branches                             | 
| DELETE /projects/:id/branches/:branchName  | Delete a local branch - ?force=true                      | 
| GET /projects/:id/branches/remote          | Get a list of remote branches                            | 
| GET /projects/:id/branches/remote/*/status | Get branch status - commit counts/ahead/behind           | 
| POST /projects/:id/branches                | Set the active local branch                              | 
| GET /projects/:id/remotes                  | Get a list of remotes                                    | 
| POST /projects/:id/remotes                 | Add a remote                                             | 
| DELETE /projects/:id/remotes/:remoteName   | Delete a remote                                          | 
| PUT /projects/:id/remotes/:remoteName      | Update a remote                                          | 

| Comms API                                  |                                                          | 
|--------------------------------------------|----------------------------------------------------------| 
| WebSocket /comms                           | [Realtime comms between runtime and editor](Runtime-Editor-Comms-protocol)                |

</details>


### Internal API

This is a snapshot of how the api is split across source files, and how each of those files reaches into the runtime api. This is a pain to manually generate, so there may be omissions and could likely fall out of sync with reality as things are rationalised.


![](images/runtime-api/nr-api-runtime-map-1.png)

<details>

|                              |                                                                                                                                                                                                                                                                              |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            | 
|------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------| 
| api/admin/flow.js            | `GET /flow/:id`<br/>`POST /flow`<br/>`DELETE /flow/:id`<br/>`PUT /flow/:id`                                                                                                                                                                                                  | runtime.log.audit<br/>runtime.nodes.getFlow(id)<br/>runtime.nodes.addFlow(flow)<br/>runtime.nodes.updateFlow(id,flow)<br/>runtime.nodes.removeFlow(id)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | 
| api/admin/flows.js           | `GET /flows`<br/>`POST /flows`                                                                                                                                                                                                                                               | runtime.log.audit<br/>runtime.log.warn<br/>runtime.nodes.loadFlows<br/>runtime.nodes.getFlows<br/>runtime.nodes.setFlows                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | 
| api/admin/nodes.js           | `GET /nodes`<br/>`POST /nodes`<br/>`GET /\/nodes\/((@[^\/]+\/)?[^\/]+)$/`<br/>`PUT /\/nodes\/((@[^\/]+\/)?[^\/]+)$/`<br/>`DELETE /\/nodes\/((@[^\/]+\/)?[^\/]+)$/`<br/>`GET /\/nodes\/((@[^\/]+\/)?[^\/]+)\/([^\/]+)$/`<br/>`PUT /\/nodes\/((@[^\/]+\/)?[^\/]+)\/([^\/]+)$/` | runtime.nodes.enableNode<br/>runtime.nodes.getModuleInfo<br/>runtime.nodes.getNodeConfig<br/>runtime.nodes.getNodeConfigs<br/>runtime.nodes.getNodeIcons<br/>runtime.log.audit<br/>runtime.nodes.disableNode<br/>runtime.nodes.getNodeInfo<br/>runtime.nodes.getNodeList<br/>runtime.nodes.installModule<br/>runtime.nodes.uninstallModule                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 | 
| api/editor/comms.js          | `WS /comms`                                                                                                                                                                                                                                                                  | runtime.log.audit<br/>runtime.log.trace<br/>runtime.log.warn<br/>runtime.settings.adminAuth<br/>runtime.settings.disableEditor<br/>runtime.settings.httpAdminRoot<br/>runtime.settings.webSocketKeepAliveTime<br/>runtime.events.on<br/>runtime.events.removeListener                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      | 
| api/editor/credentials.js    | `GET /credentials/:type/:id`                                                                                                                                                                                                                                                 | runtime.log.audit<br/>runtime.nodes.getCredentials<br/>runtime.nodes.getCredentialDefinition                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               | 
| api/editor/index.js          |                                                                                                                                                                                                                                                                              | runtime.isStarted<br/>runtime.i18n.registerMessageCatalogs<br/>runtime.log.error                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | 
| api/editor/library.js        | `POST /library/flows\/.*/`<br/>`GET /library/flows\/.*/`<br/>`GET /library/flows`                                                                                                                                                                                            | runtime.log.audit<br/>runtime.log.warn<br/>runtime.nodes.getNodeExampleFlows<br/>runtime.nodes.getNodeExampleFlowPath<br/>runtime.storage.getLibraryEntry<br/>runtime.storage.saveLibraryEntry<br/>runtime.storage.getAllFlows<br/>runtime.storage.getFlow<br/>runtime.storage.saveFlow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    | 
| api/editor/locales.js        | `GET /locales/nodes`<br/>`GET /locales\/(.+)\/?$/`                                                                                                                                                                                                                           | runtime.nodes.getNodeList<br/>runtime.i18n.i<br/>runtime.i18n.catalog                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      | 
| api/editor/projects/index.js | `* /projects/*`                                                                                                                                                                                                                                                              | runtime.storage.projects.abortMerge<br/>runtime.storage.projects.addRemote<br/>runtime.storage.projects.commit<br/>runtime.storage.projects.createProject<br/>runtime.storage.projects.deleteBranch<br/>runtime.storage.projects.deleteProject<br/>runtime.storage.projects.getBranchStatus<br/>runtime.storage.projects.getBranches<br/>runtime.storage.projects.getBranches<br/>runtime.storage.projects.getCommit<br/>runtime.storage.projects.getCommits<br/>runtime.storage.projects.getFile<br/>runtime.storage.projects.getFileDiff<br/>runtime.storage.projects.getFiles<br/>runtime.storage.projects.getProject<br/>runtime.storage.projects.getRemotes<br/>runtime.storage.projects.getStatus<br/>runtime.storage.projects.initialiseProject<br/>runtime.storage.projects.listProjects<br/>runtime.storage.projects.pull<br/>runtime.storage.projects.push<br/>runtime.storage.projects.removeRemote<br/>runtime.storage.projects.resolveMerge<br/>runtime.storage.projects.revertFile<br/>runtime.storage.projects.setActiveProject<br/>runtime.storage.projects.setBranch<br/>runtime.storage.projects.stageFile<br/>runtime.storage.projects.stageFile<br/>runtime.storage.projects.unstageFile<br/>runtime.storage.projects.unstageFile<br/>runtime.storage.projects.updateProject<br/>runtime.storage.projects.updateRemote | 
| api/editor/settings.js       | `GET /settings`<br/>`GET /settings/user`<br/>`POST /settings/user`                                                                                                                                                                                                           | runtime.log.audit<br/>runtime.nodes.getCredentialKeyType<br/>runtime.nodes.paletteEditorEnabled<br/>runtime.storage.projects.getActiveProject<br/>runtime.storage.projects.flowFileExists<br/>runtime.storage.projects.getFlowFilename<br/>runtime.storage.projects.getCredentialsFilename<br/>runtime.storage.projects.getGlobalGitUser<br/>runtime.settings.httpNodeRoot<br/>runtime.settings.paletteCategories<br/>runtime.settings.flowFilePretty<br/>runtime.settings.getUserSettings<br/>runtime.settings.setUserSettings                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            | 
| api/editor/sshkeys.js        | `GET /settings/user/keys`<br/>`POST /settings/user/keys`<br/>`GET /settings/user/keys/:id`<br/>`DELETE /settings/user/keys/:id`                                                                                                                                              | runtime.storage.projects.ssh.listSSHKeys<br/>runtime.storage.projects.ssh.getSSHKey<br/>runtime.storage.projects.ssh.generateSSHKey<br/>runtime.storage.projects.ssh.deleteSSHKey                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          | 
| api/editor/theme.js          | `GET /theme/*`                                                                                                                                                                                                                                                               | runtime.version<br/>runtime.settings.editorTheme                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | 
| api/editor/ui.js             | `GET /`<br/>`GET /[public resources]`<br/>GET /icons<br/>GET /icons/:module/:icon<br/>GET /icons/:scope/:module/:icon                                                                                                                                                        | runtime.nodes.getNodeIconPath                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              | 
| api/auth/index.js            | `GET /auth/login`<br/>`POST /auth/token`<br/>`POST /auth/revoke`                                                                                                                                                                                                             | api/auth/strategies.js<br/>runtime.settings.adminAuth<br/>runtime.settings.httpAdminRoot<br/>runtime.settings.editorTheme<br/>runtime.log.audit                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            | 
| api/auth/tokens.js           |                                                                                                                                                                                                                                                                              | runtime.storage.getSessions<br/>runtime.storage.saveSessions                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               | 

</details>

### Internal API - v2

The existing API has some issues:

 - as seen in the image above, a lots of overlapping links between the editor api and the runtime api
 - the editor api knows about the user making a request, the runtime api doesn't

In order to provide a clean api between the two, some simplification is needed. The detail is still being worked on, but essentially a new runtime api needs to be defined that provides a higher level of abstraction of the existing internal API.

Guidelines for the new API:

 - Each HTTP request should map to a single call into the runtime api
 - Each function of the runtime api will accept a user object
 - Each function of the runtime api will return a promise that resolves with data to return or rejects with an error to report

![](images/runtime-api/nr-api-runtime-map-2.png)

The following table shows the simplified runtime api.

> NOL: this is a work in progress, still need to figure out projects, comms and auth

<details>

|||||
|-----|---------------|----------------------|-------------|
|**Authentication**||||
|api/auth/index.js|GET /auth/login|Get the active authentication scheme|*tbd*|
|api/auth/index.js|POST /auth/token|Exchange credentials for access token||
|api/auth/index.js|POST /auth/revoke|Revoke an access token||
|||||
|**Runtime API**||||
|api/admin/flows.js|GET /flows|Get the active flow configuration|runtime.flows.getFlows|
|api/admin/flows.js|POST /flows|Set the active flow configuration|runtime.flows.setFlows|
|api/admin/flow.js|POST /flow|Add a flow to the active configuration|runtime.flows.addFlow|
|api/admin/flow.js|GET /flow/:id|Get an individual flow configuration|runtime.flows.getFlow|
|api/admin/flow.js|PUT /flow/:id|Update an individual flow configuration|runtime.flows.updateFlow|
|api/admin/flow.js|DELETE /flow/:id|Delete an individual flow configuration|runtime.flows.deleteFlow|
|api/admin/nodes.js|GET /nodes|Get a list of the installed nodes|runtime.nodes.getModuleList|
|api/admin/nodes.js|POST /nodes|Install a new node module|runtime.nodes.addModule|
|api/admin/nodes.js|GET /nodes/:module|Get a node module_s information|runtime.nodes.getModule|
|api/admin/nodes.js|PUT /nodes/:module|Enable/Disable a node module|runtime.nodes.enableModule / runtime.nodes.disableModule|
|api/admin/nodes.js|DELETE /nodes/:module|Remove a node module|runtime.nodes.removeModule|
|api/admin/nodes.js|GET /nodes/:module/:set|Get a node module set information|runtime.nodes.getNodeSet|
|api/admin/nodes.js|PUT /nodes/:module/:set|Enable/Disable a node set|runtime.nodes.enableNodeSet / runtime.nodes.disableNodeSet|
|||||
|**Editor API**||||
|api/editor/ui.js|GET /|Get the editor html||
|api/editor/ui.js|GET /red/*|Get the main editor js/css/images||
|api/editor/ui.js|GET /vendor/*|Get 3rd-party libraries used by the editor||
|api/editor/settings.js|GET /settings|Get the runtime settings|runtime.settings.getRuntimeSettings|
|api/editor/settings.js|GET /settings/user|Get the user-specific settings|runtime.settings.getUserSettings|
|api/editor/settings.js|POST /settings/user|Set the user-specific settings|runtime.settings.setUserSettings|
|api/editor/sshkeys.js|GET /settings/user/keys|Get the user_s ssh keys|runtime.settings.getUserKeys|
|api/editor/sshkeys.js|GET /settings/user/keys/:id|Get a public key|runtime.setting.getUserKey|
|api/editor/sshkeys.js|POST /settings/user/keys|Generate a new key pair|runtime.settings.generateUserKey|
|api/editor/sshkeys.js|DELETE /settings/user/keys/:id|Delete a key pair|runtime.settings.removeUserKey|
|api/editor/credentials.js|GET /credentials/:type/:id|Get credentials for a given node|runtime.flows.getNodeCredentials|
|api/editor/locales.js|GET /locales/nodes|Get message catalogs for all known nodes|runtime.nodes.getModuleCatalogs|
|api/editor/locales.js|GET /locales/:module|Get message catalog for a specific node module|runtime.nodes.getModuleCatalog|
|api/editor/theme.js|GET /theme/*|Get custom resources for the editorTheme||
|api/editor/ui.js|GET /icons|Get the list of all available node icons|runtime.nodes.getIconList|
|api/editor/ui.js|GET /icons/:module/:icon|Get a module-provided node icon|runtime.nodes.getIcon|
|api/editor/ui.js|GET /icons/:icon|Get a node icon from the core set||
|||||
|**Library API**||||
|api/editor/library.js|POST /library/flows/*||runtime.library.setEntry|
|api/editor/library.js|GET /library/flows/*||runtime.library.getEntry|
|api/editor/library.js|GET /library/flows||runtime.library.getEntries|
|api/editor/library.js|GET /library/:type/*|||
|api/editor/library.js|POST /library/:type/*|||
|||||
|**Projects API**||||
|api/editor/projects/index.js|GET /projects|List all projects|*tbd*|
|api/editor/projects/index.js|POST /projects|Create project||
|api/editor/projects/index.js|GET /projects/:id|Get project metadata||
|api/editor/projects/index.js|PUT /projects/:id|Update a project||
|api/editor/projects/index.js|DELETE /projects/:id|Delete project||
|api/editor/projects/index.js|GET /projects/:id/status|Get project status - files/commit counts/branch info||
|api/editor/projects/index.js|GET /projects/:id/files|Project file listing||
|api/editor/projects/index.js|GET /projects/:id/files/:treeish/*|Get file content in a given tree (index/stage)||
|api/editor/projects/index.js|DELETE /projects/:id/files/_/*|Revert a file (delete from the stage tree)||
|api/editor/projects/index.js|POST /projects/:id/stage/*|Stage a file||
|api/editor/projects/index.js|POST /projects/:id/stage|Stage multiple files||
|api/editor/projects/index.js|POST /projects/:id/commit|Commit changes||
|api/editor/projects/index.js|DELETE /projects/:id/stage/*|Unstage a file||
|api/editor/projects/index.js|DELETE /projects/:id/stage|Unstage multiple files||
|api/editor/projects/index.js|GET /projects/:id/diff/:type/*|Get a file diff||
|api/editor/projects/index.js|GET /projects/:id/commits|Get a list of commits||
|api/editor/projects/index.js|GET /projects/:id/commits/:sha|Get an individual commit details||
|api/editor/projects/index.js|POST /projects/:id/push/?*|Push local commits to remote||
|api/editor/projects/index.js|POST /projects/:id/pull/?*|Pull remote commits||
|api/editor/projects/index.js|DELETE /projects/:id/merge|Abort an ongoing merge||
|api/editor/projects/index.js|POST /projects/:id/resolve/*|Resolve a merge||
|api/editor/projects/index.js|GET /projects/:id/branches|Get a list of local branches||
|api/editor/projects/index.js|DELETE /projects/:id/branches/:branchName|Delete a local branch - ?force=true||
|api/editor/projects/index.js|GET /projects/:id/branches/remote|Get a list of remote branches||
|api/editor/projects/index.js|GET /projects/:id/branches/remote/*/status|Get branch status - commit counts/ahead/behind||
|api/editor/projects/index.js|POST /projects/:id/branches|Set the active local branch||
|api/editor/projects/index.js|GET /projects/:id/remotes|Get a list of remotes||
|api/editor/projects/index.js|POST /projects/:id/remotes|Add a remote||
|api/editor/projects/index.js|DELETE /projects/:id/remotes/:remoteName|Delete a remote||
|api/editor/projects/index.js|PUT /projects/:id/remotes/:remoteName|Update a remote|
|||||
|**Comms API**||||
|api/editor/comms.js|WebSocket /comms|Realtime comms between runtime and editor|*tbd*|
</details>

# Work in progress API

## Objects

<dl>
<dt><a href="#RED">RED</a> : <code>object</code></dt>
<dd></dd>
</dl>

## Typedefs

<dl>
<dt><a href="#CommsConnection">CommsConnection</a> : <code>object</code></dt>
<dd></dd>
<dt><a href="#Flows">Flows</a> : <code>object</code></dt>
<dd></dd>
<dt><a href="#Flow">Flow</a> : <code>object</code></dt>
<dd></dd>
<dt><a href="#User">User</a> : <code>object</code></dt>
<dd><p>A user accessing the API</p>
</dd>
</dl>

<a name="RED"></a>

## RED : <code>object</code>
**Kind**: global namespace  

* [RED](#RED) : <code>object</code>
    * [.comms](#RED.comms) : <code>object</code>
        * [.addConnection(opts)](#RED.comms.addConnection) ⇒ <code>Promise.&lt;Object&gt;</code>
        * [.removeConnection(opts)](#RED.comms.removeConnection) ⇒ <code>Promise.&lt;Object&gt;</code>
        * [.subscribe(opts)](#RED.comms.subscribe) ⇒ <code>Promise.&lt;Object&gt;</code>
        * [.unsubscribe(opts)](#RED.comms.unsubscribe) ⇒ <code>Promise.&lt;Object&gt;</code>
    * [.flows](#RED.flows) : <code>object</code>
        * [.getFlows(opts)](#RED.flows.getFlows) ⇒ [<code>Promise.&lt;Flows&gt;</code>](#Flows)
        * [.setFlows(opts)](#RED.flows.setFlows) ⇒ [<code>Promise.&lt;Flows&gt;</code>](#Flows)
        * [.addFlow(opts)](#RED.flows.addFlow) ⇒ <code>Promise.&lt;String&gt;</code>
        * [.getFlow(opts)](#RED.flows.getFlow) ⇒ [<code>Promise.&lt;Flow&gt;</code>](#Flow)
        * [.updateFlow(opts)](#RED.flows.updateFlow) ⇒ <code>Promise.&lt;String&gt;</code>
        * [.deleteFlow(opts)](#RED.flows.deleteFlow) ⇒ <code>Promise</code>
        * [.getNodeCredentials(opts)](#RED.flows.getNodeCredentials) ⇒ <code>Promise.&lt;Object&gt;</code>
    * [.library](#RED.library) : <code>object</code>
        * [.getEntry(opts)](#RED.library.getEntry) ⇒ <code>Promise.&lt;(String\|Object)&gt;</code>
        * [.saveEntry(opts)](#RED.library.saveEntry) ⇒ <code>Promise</code>
        * [.getEntries(opts)](#RED.library.getEntries) ⇒ <code>Promise.&lt;Object&gt;</code>
    * [.nodes](#RED.nodes) : <code>object</code>
        * [.getNodeInfo(opts)](#RED.nodes.getNodeInfo) ⇒ <code>Promise.&lt;NodeInfo&gt;</code>
        * [.getNodeList(opts)](#RED.nodes.getNodeList) ⇒ <code>Promise.&lt;NodeList&gt;</code>
        * [.getNodeConfig(opts)](#RED.nodes.getNodeConfig) ⇒ <code>Promise.&lt;String&gt;</code>
        * [.getNodeConfigs(opts)](#RED.nodes.getNodeConfigs) ⇒ <code>Promise.&lt;String&gt;</code>
        * [.getModuleInfo(opts)](#RED.nodes.getModuleInfo) ⇒ <code>Promise.&lt;ModuleInfo&gt;</code>
        * [.addModule(opts)](#RED.nodes.addModule) ⇒ <code>Promise.&lt;ModuleInfo&gt;</code>
        * [.removeModule(opts)](#RED.nodes.removeModule) ⇒ <code>Promise</code>
        * [.setModuleState(opts)](#RED.nodes.setModuleState) ⇒ <code>Promise.&lt;ModuleInfo&gt;</code>
        * [.setNodeSetState(opts)](#RED.nodes.setNodeSetState) ⇒ <code>Promise.&lt;ModuleInfo&gt;</code>
        * [.getIconList(opts)](#RED.nodes.getIconList) ⇒ <code>Promise.&lt;IconList&gt;</code>
        * [.getIcon(opts)](#RED.nodes.getIcon) ⇒ <code>Promise.&lt;Buffer&gt;</code>
    * [.projects](#RED.projects) : <code>object</code>
        * [.listProjects(opts)](#RED.projects.listProjects) ⇒ <code>Promise.&lt;Object&gt;</code>
        * [.createProject(opts)](#RED.projects.createProject) ⇒ <code>Promise.&lt;Object&gt;</code>
        * [.initialiseProject(opts)](#RED.projects.initialiseProject) ⇒ <code>Promise.&lt;Object&gt;</code>
        * [.getActiveProject(opts)](#RED.projects.getActiveProject) ⇒ <code>Promise.&lt;Object&gt;</code>
        * [.setActiveProject(opts)](#RED.projects.setActiveProject) ⇒ <code>Promise.&lt;Object&gt;</code>
        * [.getProject(opts)](#RED.projects.getProject) ⇒ <code>Promise.&lt;Object&gt;</code>
        * [.updateProject(opts)](#RED.projects.updateProject) ⇒ <code>Promise.&lt;Object&gt;</code>
        * [.deleteProject(opts)](#RED.projects.deleteProject) ⇒ <code>Promise.&lt;Object&gt;</code>
        * [.getStatus(opts)](#RED.projects.getStatus) ⇒ <code>Promise.&lt;Object&gt;</code>
        * [.getBranches(opts)](#RED.projects.getBranches) ⇒ <code>Promise.&lt;Object&gt;</code>
        * [.getBranchStatus(opts)](#RED.projects.getBranchStatus) ⇒ <code>Promise.&lt;Object&gt;</code>
        * [.setBranch(opts)](#RED.projects.setBranch) ⇒ <code>Promise.&lt;Object&gt;</code>
        * [.deleteBranch(opts)](#RED.projects.deleteBranch) ⇒ <code>Promise.&lt;Object&gt;</code>
        * [.commit(opts)](#RED.projects.commit) ⇒ <code>Promise.&lt;Object&gt;</code>
        * [.getCommit(opts)](#RED.projects.getCommit) ⇒ <code>Promise.&lt;Object&gt;</code>
        * [.getCommits(opts)](#RED.projects.getCommits) ⇒ <code>Promise.&lt;Array&gt;</code>
        * [.abortMerge(opts)](#RED.projects.abortMerge) ⇒ <code>Promise.&lt;Object&gt;</code>
        * [.resolveMerge(opts)](#RED.projects.resolveMerge) ⇒ <code>Promise.&lt;Object&gt;</code>
        * [.getFiles(opts)](#RED.projects.getFiles) ⇒ <code>Promise.&lt;Object&gt;</code>
        * [.getFile(opts)](#RED.projects.getFile) ⇒ <code>Promise.&lt;String&gt;</code>
        * [.stageFile(opts)](#RED.projects.stageFile) ⇒ <code>Promise.&lt;Object&gt;</code>
        * [.unstageFile(opts)](#RED.projects.unstageFile) ⇒ <code>Promise.&lt;Object&gt;</code>
        * [.revertFile(opts)](#RED.projects.revertFile) ⇒ <code>Promise.&lt;Object&gt;</code>
        * [.getFileDiff(opts)](#RED.projects.getFileDiff) ⇒ <code>Promise.&lt;Object&gt;</code>
        * [.getRemotes(opts)](#RED.projects.getRemotes) ⇒ <code>Promise.&lt;Object&gt;</code>
        * [.addRemote(opts)](#RED.projects.addRemote) ⇒ <code>Promise.&lt;Object&gt;</code>
        * [.removeRemote(opts)](#RED.projects.removeRemote) ⇒ <code>Promise.&lt;Object&gt;</code>
        * [.updateRemote(opts)](#RED.projects.updateRemote) ⇒ <code>Promise.&lt;Object&gt;</code>
        * [.pull(opts)](#RED.projects.pull) ⇒ <code>Promise.&lt;Object&gt;</code>
        * [.push(opts)](#RED.projects.push) ⇒ <code>Promise.&lt;Object&gt;</code>
    * [.settings](#RED.settings) : <code>object</code>
        * [.getRuntimeSettings(opts)](#RED.settings.getRuntimeSettings) ⇒ <code>Promise.&lt;Object&gt;</code>
        * [.getUserSettings(opts)](#RED.settings.getUserSettings) ⇒ <code>Promise.&lt;Object&gt;</code>
        * [.updateUserSettings(opts)](#RED.settings.updateUserSettings) ⇒ <code>Promise.&lt;Object&gt;</code>
        * [.getUserKeys(opts)](#RED.settings.getUserKeys) ⇒ <code>Promise.&lt;Object&gt;</code>
        * [.getUserKey(opts)](#RED.settings.getUserKey) ⇒ <code>Promise.&lt;String&gt;</code>
        * [.generateUserKey(opts)](#RED.settings.generateUserKey) ⇒ <code>Promise.&lt;String&gt;</code>
        * [.removeUserKey(opts)](#RED.settings.removeUserKey) ⇒ <code>Promise</code>
    * [.isStarted(opts)](#RED.isStarted) ⇒ <code>Promise.&lt;Boolean&gt;</code>
    * [.version(opts)](#RED.version) ⇒ <code>Promise.&lt;String&gt;</code>


* * *

<a name="RED.comms"></a>

### RED.comms : <code>object</code>
**Kind**: static namespace of [<code>RED</code>](#RED)  

* [.comms](#RED.comms) : <code>object</code>
    * [.addConnection(opts)](#RED.comms.addConnection) ⇒ <code>Promise.&lt;Object&gt;</code>
    * [.removeConnection(opts)](#RED.comms.removeConnection) ⇒ <code>Promise.&lt;Object&gt;</code>
    * [.subscribe(opts)](#RED.comms.subscribe) ⇒ <code>Promise.&lt;Object&gt;</code>
    * [.unsubscribe(opts)](#RED.comms.unsubscribe) ⇒ <code>Promise.&lt;Object&gt;</code>


* * *

<a name="RED.comms.addConnection"></a>

#### comms.addConnection(opts) ⇒ <code>Promise.&lt;Object&gt;</code>
Registers a new comms connection

**Kind**: static method of [<code>comms</code>](#RED.comms)  
**Returns**: <code>Promise.&lt;Object&gt;</code> - - resolves when complete  

| Param | Type | Description |
| --- | --- | --- |
| opts | <code>Object</code> |  |
| opts.user | [<code>User</code>](#User) | the user calling the api |
| opts.client | [<code>CommsConnection</code>](#CommsConnection) | the client connection |


* * *

<a name="RED.comms.removeConnection"></a>

#### comms.removeConnection(opts) ⇒ <code>Promise.&lt;Object&gt;</code>
Unregisters a comms connection

**Kind**: static method of [<code>comms</code>](#RED.comms)  
**Returns**: <code>Promise.&lt;Object&gt;</code> - - resolves when complete  

| Param | Type | Description |
| --- | --- | --- |
| opts | <code>Object</code> |  |
| opts.user | [<code>User</code>](#User) | the user calling the api |
| opts.client | [<code>CommsConnection</code>](#CommsConnection) | the client connection |


* * *

<a name="RED.comms.subscribe"></a>

#### comms.subscribe(opts) ⇒ <code>Promise.&lt;Object&gt;</code>
Subscribes a comms connection to a given topic. Currently, all clients get
automatically subscribed to everything and cannot unsubscribe. Sending a subscribe
request will trigger retained messages to be sent.

**Kind**: static method of [<code>comms</code>](#RED.comms)  
**Returns**: <code>Promise.&lt;Object&gt;</code> - - resolves when complete  

| Param | Type | Description |
| --- | --- | --- |
| opts | <code>Object</code> |  |
| opts.user | [<code>User</code>](#User) | the user calling the api |
| opts.client | [<code>CommsConnection</code>](#CommsConnection) | the client connection |
| opts.topic | <code>String</code> | the topic to subscribe to |


* * *

<a name="RED.comms.unsubscribe"></a>

#### comms.unsubscribe(opts) ⇒ <code>Promise.&lt;Object&gt;</code>
TODO: Unsubscribes a comms connection from a given topic

**Kind**: static method of [<code>comms</code>](#RED.comms)  
**Returns**: <code>Promise.&lt;Object&gt;</code> - - resolves when complete  

| Param | Type | Description |
| --- | --- | --- |
| opts | <code>Object</code> |  |
| opts.user | [<code>User</code>](#User) | the user calling the api |
| opts.client | [<code>CommsConnection</code>](#CommsConnection) | the client connection |
| opts.topic | <code>String</code> | the topic to unsubscribe from |


* * *

<a name="RED.flows"></a>

### RED.flows : <code>object</code>
**Kind**: static namespace of [<code>RED</code>](#RED)  

* [.flows](#RED.flows) : <code>object</code>
    * [.getFlows(opts)](#RED.flows.getFlows) ⇒ [<code>Promise.&lt;Flows&gt;</code>](#Flows)
    * [.setFlows(opts)](#RED.flows.setFlows) ⇒ [<code>Promise.&lt;Flows&gt;</code>](#Flows)
    * [.addFlow(opts)](#RED.flows.addFlow) ⇒ <code>Promise.&lt;String&gt;</code>
    * [.getFlow(opts)](#RED.flows.getFlow) ⇒ [<code>Promise.&lt;Flow&gt;</code>](#Flow)
    * [.updateFlow(opts)](#RED.flows.updateFlow) ⇒ <code>Promise.&lt;String&gt;</code>
    * [.deleteFlow(opts)](#RED.flows.deleteFlow) ⇒ <code>Promise</code>
    * [.getNodeCredentials(opts)](#RED.flows.getNodeCredentials) ⇒ <code>Promise.&lt;Object&gt;</code>


* * *

<a name="RED.flows.getFlows"></a>

#### flows.getFlows(opts) ⇒ [<code>Promise.&lt;Flows&gt;</code>](#Flows)
Gets the current flow configuration

**Kind**: static method of [<code>flows</code>](#RED.flows)  
**Returns**: [<code>Promise.&lt;Flows&gt;</code>](#Flows) - - the active flow configuration  

| Param | Type | Description |
| --- | --- | --- |
| opts | <code>Object</code> |  |
| opts.user | [<code>User</code>](#User) | the user calling the api |


* * *

<a name="RED.flows.setFlows"></a>

#### flows.setFlows(opts) ⇒ [<code>Promise.&lt;Flows&gt;</code>](#Flows)
Sets the current flow configuration

**Kind**: static method of [<code>flows</code>](#RED.flows)  
**Returns**: [<code>Promise.&lt;Flows&gt;</code>](#Flows) - - the active flow configuration  

| Param | Type | Description |
| --- | --- | --- |
| opts | <code>Object</code> |  |
| opts.user | [<code>User</code>](#User) | the user calling the api |


* * *

<a name="RED.flows.addFlow"></a>

#### flows.addFlow(opts) ⇒ <code>Promise.&lt;String&gt;</code>
Adds a flow configuration

**Kind**: static method of [<code>flows</code>](#RED.flows)  
**Returns**: <code>Promise.&lt;String&gt;</code> - - the id of the added flow  

| Param | Type | Description |
| --- | --- | --- |
| opts | <code>Object</code> |  |
| opts.user | [<code>User</code>](#User) | the user calling the api |
| opts.flow | <code>Object</code> | the flow to add |


* * *

<a name="RED.flows.getFlow"></a>

#### flows.getFlow(opts) ⇒ [<code>Promise.&lt;Flow&gt;</code>](#Flow)
Gets an individual flow configuration

**Kind**: static method of [<code>flows</code>](#RED.flows)  
**Returns**: [<code>Promise.&lt;Flow&gt;</code>](#Flow) - - the active flow configuration  

| Param | Type | Description |
| --- | --- | --- |
| opts | <code>Object</code> |  |
| opts.user | [<code>User</code>](#User) | the user calling the api |
| opts.id | <code>Object</code> | the id of the flow to retrieve |


* * *

<a name="RED.flows.updateFlow"></a>

#### flows.updateFlow(opts) ⇒ <code>Promise.&lt;String&gt;</code>
Updates an existing flow configuration

**Kind**: static method of [<code>flows</code>](#RED.flows)  
**Returns**: <code>Promise.&lt;String&gt;</code> - - the id of the updated flow  

| Param | Type | Description |
| --- | --- | --- |
| opts | <code>Object</code> |  |
| opts.user | [<code>User</code>](#User) | the user calling the api |
| opts.id | <code>Object</code> | the id of the flow to update |
| opts.flow | <code>Object</code> | the flow configuration |


* * *

<a name="RED.flows.deleteFlow"></a>

#### flows.deleteFlow(opts) ⇒ <code>Promise</code>
Deletes a flow

**Kind**: static method of [<code>flows</code>](#RED.flows)  
**Returns**: <code>Promise</code> - - resolves if successful  

| Param | Type | Description |
| --- | --- | --- |
| opts | <code>Object</code> |  |
| opts.user | [<code>User</code>](#User) | the user calling the api |
| opts.id | <code>Object</code> | the id of the flow to delete |


* * *

<a name="RED.flows.getNodeCredentials"></a>

#### flows.getNodeCredentials(opts) ⇒ <code>Promise.&lt;Object&gt;</code>
Gets the safe credentials for a node

**Kind**: static method of [<code>flows</code>](#RED.flows)  
**Returns**: <code>Promise.&lt;Object&gt;</code> - - the safe credentials  

| Param | Type | Description |
| --- | --- | --- |
| opts | <code>Object</code> |  |
| opts.user | [<code>User</code>](#User) | the user calling the api |
| opts.type | <code>String</code> | the node type to return the credential information for |
| opts.id | <code>String</code> | the node id |


* * *

<a name="RED.library"></a>

### RED.library : <code>object</code>
**Kind**: static namespace of [<code>RED</code>](#RED)  

* [.library](#RED.library) : <code>object</code>
    * [.getEntry(opts)](#RED.library.getEntry) ⇒ <code>Promise.&lt;(String\|Object)&gt;</code>
    * [.saveEntry(opts)](#RED.library.saveEntry) ⇒ <code>Promise</code>
    * [.getEntries(opts)](#RED.library.getEntries) ⇒ <code>Promise.&lt;Object&gt;</code>


* * *

<a name="RED.library.getEntry"></a>

#### library.getEntry(opts) ⇒ <code>Promise.&lt;(String\|Object)&gt;</code>
Gets an entry from the library.

**Kind**: static method of [<code>library</code>](#RED.library)  
**Returns**: <code>Promise.&lt;(String\|Object)&gt;</code> - - resolves when complete  

| Param | Type | Description |
| --- | --- | --- |
| opts | <code>Object</code> |  |
| opts.user | [<code>User</code>](#User) | the user calling the api |
| opts.type | <code>String</code> | the type of entry |
| opts.path | <code>String</code> | the path of the entry |


* * *

<a name="RED.library.saveEntry"></a>

#### library.saveEntry(opts) ⇒ <code>Promise</code>
Saves an entry to the library

**Kind**: static method of [<code>library</code>](#RED.library)  
**Returns**: <code>Promise</code> - - resolves when complete  

| Param | Type | Description |
| --- | --- | --- |
| opts | <code>Object</code> |  |
| opts.user | [<code>User</code>](#User) | the user calling the api |
| opts.type | <code>String</code> | the type of entry |
| opts.path | <code>String</code> | the path of the entry |
| opts.meta | <code>Object</code> | any meta data associated with the entry |
| opts.body | <code>String</code> | the body of the entry |


* * *

<a name="RED.library.getEntries"></a>

#### library.getEntries(opts) ⇒ <code>Promise.&lt;Object&gt;</code>
Returns a complete listing of all entries of a given type in the library.

**Kind**: static method of [<code>library</code>](#RED.library)  
**Returns**: <code>Promise.&lt;Object&gt;</code> - - the entry listing  

| Param | Type | Description |
| --- | --- | --- |
| opts | <code>Object</code> |  |
| opts.user | [<code>User</code>](#User) | the user calling the api |
| opts.type | <code>String</code> | the type of entry |


* * *

<a name="RED.nodes"></a>

### RED.nodes : <code>object</code>
**Kind**: static namespace of [<code>RED</code>](#RED)  

* [.nodes](#RED.nodes) : <code>object</code>
    * [.getNodeInfo(opts)](#RED.nodes.getNodeInfo) ⇒ <code>Promise.&lt;NodeInfo&gt;</code>
    * [.getNodeList(opts)](#RED.nodes.getNodeList) ⇒ <code>Promise.&lt;NodeList&gt;</code>
    * [.getNodeConfig(opts)](#RED.nodes.getNodeConfig) ⇒ <code>Promise.&lt;String&gt;</code>
    * [.getNodeConfigs(opts)](#RED.nodes.getNodeConfigs) ⇒ <code>Promise.&lt;String&gt;</code>
    * [.getModuleInfo(opts)](#RED.nodes.getModuleInfo) ⇒ <code>Promise.&lt;ModuleInfo&gt;</code>
    * [.addModule(opts)](#RED.nodes.addModule) ⇒ <code>Promise.&lt;ModuleInfo&gt;</code>
    * [.removeModule(opts)](#RED.nodes.removeModule) ⇒ <code>Promise</code>
    * [.setModuleState(opts)](#RED.nodes.setModuleState) ⇒ <code>Promise.&lt;ModuleInfo&gt;</code>
    * [.setNodeSetState(opts)](#RED.nodes.setNodeSetState) ⇒ <code>Promise.&lt;ModuleInfo&gt;</code>
    * [.getIconList(opts)](#RED.nodes.getIconList) ⇒ <code>Promise.&lt;IconList&gt;</code>
    * [.getIcon(opts)](#RED.nodes.getIcon) ⇒ <code>Promise.&lt;Buffer&gt;</code>


* * *

<a name="RED.nodes.getNodeInfo"></a>

#### nodes.getNodeInfo(opts) ⇒ <code>Promise.&lt;NodeInfo&gt;</code>
Gets the info of an individual node set

**Kind**: static method of [<code>nodes</code>](#RED.nodes)  
**Returns**: <code>Promise.&lt;NodeInfo&gt;</code> - - the node information  

| Param | Type | Description |
| --- | --- | --- |
| opts | <code>Object</code> |  |
| opts.user | [<code>User</code>](#User) | the user calling the api |
| opts.id | <code>String</code> | the id of the node set to return |


* * *

<a name="RED.nodes.getNodeList"></a>

#### nodes.getNodeList(opts) ⇒ <code>Promise.&lt;NodeList&gt;</code>
Gets the list of node modules installed in the runtime

**Kind**: static method of [<code>nodes</code>](#RED.nodes)  
**Returns**: <code>Promise.&lt;NodeList&gt;</code> - - the list of node modules  

| Param | Type | Description |
| --- | --- | --- |
| opts | <code>Object</code> |  |
| opts.user | [<code>User</code>](#User) | the user calling the api |


* * *

<a name="RED.nodes.getNodeConfig"></a>

#### nodes.getNodeConfig(opts) ⇒ <code>Promise.&lt;String&gt;</code>
Gets an individual node's html content

**Kind**: static method of [<code>nodes</code>](#RED.nodes)  
**Returns**: <code>Promise.&lt;String&gt;</code> - - the node html content  

| Param | Type | Description |
| --- | --- | --- |
| opts | <code>Object</code> |  |
| opts.user | [<code>User</code>](#User) | the user calling the api |
| opts.id | <code>String</code> | the id of the node set to return |
| opts.lang | <code>String</code> | the locale language to return |


* * *

<a name="RED.nodes.getNodeConfigs"></a>

#### nodes.getNodeConfigs(opts) ⇒ <code>Promise.&lt;String&gt;</code>
Gets all node html content

**Kind**: static method of [<code>nodes</code>](#RED.nodes)  
**Returns**: <code>Promise.&lt;String&gt;</code> - - the node html content  

| Param | Type | Description |
| --- | --- | --- |
| opts | <code>Object</code> |  |
| opts.user | [<code>User</code>](#User) | the user calling the api |
| opts.lang | <code>String</code> | the locale language to return |


* * *

<a name="RED.nodes.getModuleInfo"></a>

#### nodes.getModuleInfo(opts) ⇒ <code>Promise.&lt;ModuleInfo&gt;</code>
Gets the info of a node module

**Kind**: static method of [<code>nodes</code>](#RED.nodes)  
**Returns**: <code>Promise.&lt;ModuleInfo&gt;</code> - - the node module info  

| Param | Type | Description |
| --- | --- | --- |
| opts | <code>Object</code> |  |
| opts.user | [<code>User</code>](#User) | the user calling the api |
| opts.module | <code>String</code> | the id of the module to return |


* * *

<a name="RED.nodes.addModule"></a>

#### nodes.addModule(opts) ⇒ <code>Promise.&lt;ModuleInfo&gt;</code>
Install a new module into the runtime

**Kind**: static method of [<code>nodes</code>](#RED.nodes)  
**Returns**: <code>Promise.&lt;ModuleInfo&gt;</code> - - the node module info  

| Param | Type | Description |
| --- | --- | --- |
| opts | <code>Object</code> |  |
| opts.user | [<code>User</code>](#User) | the user calling the api |
| opts.module | <code>String</code> | the id of the module to install |
| opts.version | <code>String</code> | (optional) the version of the module to install |


* * *

<a name="RED.nodes.removeModule"></a>

#### nodes.removeModule(opts) ⇒ <code>Promise</code>
Removes a module from the runtime

**Kind**: static method of [<code>nodes</code>](#RED.nodes)  
**Returns**: <code>Promise</code> - - resolves when complete  

| Param | Type | Description |
| --- | --- | --- |
| opts | <code>Object</code> |  |
| opts.user | [<code>User</code>](#User) | the user calling the api |
| opts.module | <code>String</code> | the id of the module to remove |


* * *

<a name="RED.nodes.setModuleState"></a>

#### nodes.setModuleState(opts) ⇒ <code>Promise.&lt;ModuleInfo&gt;</code>
Enables or disables a module in the runtime

**Kind**: static method of [<code>nodes</code>](#RED.nodes)  
**Returns**: <code>Promise.&lt;ModuleInfo&gt;</code> - - the module info object  

| Param | Type | Description |
| --- | --- | --- |
| opts | <code>Object</code> |  |
| opts.user | [<code>User</code>](#User) | the user calling the api |
| opts.module | <code>String</code> | the id of the module to enable or disable |
| opts.enabled | <code>String</code> | whether the module should be enabled or disabled |


* * *

<a name="RED.nodes.setNodeSetState"></a>

#### nodes.setNodeSetState(opts) ⇒ <code>Promise.&lt;ModuleInfo&gt;</code>
Enables or disables a n individual node-set in the runtime

**Kind**: static method of [<code>nodes</code>](#RED.nodes)  
**Returns**: <code>Promise.&lt;ModuleInfo&gt;</code> - - the module info object  

| Param | Type | Description |
| --- | --- | --- |
| opts | <code>Object</code> |  |
| opts.user | [<code>User</code>](#User) | the user calling the api |
| opts.id | <code>String</code> | the id of the node-set to enable or disable |
| opts.enabled | <code>String</code> | whether the module should be enabled or disabled |


* * *

<a name="RED.nodes.getIconList"></a>

#### nodes.getIconList(opts) ⇒ <code>Promise.&lt;IconList&gt;</code>
Gets the list of all icons available in the modules installed within the runtime

**Kind**: static method of [<code>nodes</code>](#RED.nodes)  
**Returns**: <code>Promise.&lt;IconList&gt;</code> - - the list of all icons  

| Param | Type | Description |
| --- | --- | --- |
| opts | <code>Object</code> |  |
| opts.user | [<code>User</code>](#User) | the user calling the api |


* * *

<a name="RED.nodes.getIcon"></a>

#### nodes.getIcon(opts) ⇒ <code>Promise.&lt;Buffer&gt;</code>
Gets a node icon

**Kind**: static method of [<code>nodes</code>](#RED.nodes)  
**Returns**: <code>Promise.&lt;Buffer&gt;</code> - - the icon file as a Buffer  

| Param | Type | Description |
| --- | --- | --- |
| opts | <code>Object</code> |  |
| opts.user | [<code>User</code>](#User) | the user calling the api |
| opts.module | <code>String</code> | the id of the module requesting the icon |
| opts.icon | <code>String</code> | the name of the icon |


* * *

<a name="RED.projects"></a>

### RED.projects : <code>object</code>
**Kind**: static namespace of [<code>RED</code>](#RED)  

* [.projects](#RED.projects) : <code>object</code>
    * [.listProjects(opts)](#RED.projects.listProjects) ⇒ <code>Promise.&lt;Object&gt;</code>
    * [.createProject(opts)](#RED.projects.createProject) ⇒ <code>Promise.&lt;Object&gt;</code>
    * [.initialiseProject(opts)](#RED.projects.initialiseProject) ⇒ <code>Promise.&lt;Object&gt;</code>
    * [.getActiveProject(opts)](#RED.projects.getActiveProject) ⇒ <code>Promise.&lt;Object&gt;</code>
    * [.setActiveProject(opts)](#RED.projects.setActiveProject) ⇒ <code>Promise.&lt;Object&gt;</code>
    * [.getProject(opts)](#RED.projects.getProject) ⇒ <code>Promise.&lt;Object&gt;</code>
    * [.updateProject(opts)](#RED.projects.updateProject) ⇒ <code>Promise.&lt;Object&gt;</code>
    * [.deleteProject(opts)](#RED.projects.deleteProject) ⇒ <code>Promise.&lt;Object&gt;</code>
    * [.getStatus(opts)](#RED.projects.getStatus) ⇒ <code>Promise.&lt;Object&gt;</code>
    * [.getBranches(opts)](#RED.projects.getBranches) ⇒ <code>Promise.&lt;Object&gt;</code>
    * [.getBranchStatus(opts)](#RED.projects.getBranchStatus) ⇒ <code>Promise.&lt;Object&gt;</code>
    * [.setBranch(opts)](#RED.projects.setBranch) ⇒ <code>Promise.&lt;Object&gt;</code>
    * [.deleteBranch(opts)](#RED.projects.deleteBranch) ⇒ <code>Promise.&lt;Object&gt;</code>
    * [.commit(opts)](#RED.projects.commit) ⇒ <code>Promise.&lt;Object&gt;</code>
    * [.getCommit(opts)](#RED.projects.getCommit) ⇒ <code>Promise.&lt;Object&gt;</code>
    * [.getCommits(opts)](#RED.projects.getCommits) ⇒ <code>Promise.&lt;Array&gt;</code>
    * [.abortMerge(opts)](#RED.projects.abortMerge) ⇒ <code>Promise.&lt;Object&gt;</code>
    * [.resolveMerge(opts)](#RED.projects.resolveMerge) ⇒ <code>Promise.&lt;Object&gt;</code>
    * [.getFiles(opts)](#RED.projects.getFiles) ⇒ <code>Promise.&lt;Object&gt;</code>
    * [.getFile(opts)](#RED.projects.getFile) ⇒ <code>Promise.&lt;String&gt;</code>
    * [.stageFile(opts)](#RED.projects.stageFile) ⇒ <code>Promise.&lt;Object&gt;</code>
    * [.unstageFile(opts)](#RED.projects.unstageFile) ⇒ <code>Promise.&lt;Object&gt;</code>
    * [.revertFile(opts)](#RED.projects.revertFile) ⇒ <code>Promise.&lt;Object&gt;</code>
    * [.getFileDiff(opts)](#RED.projects.getFileDiff) ⇒ <code>Promise.&lt;Object&gt;</code>
    * [.getRemotes(opts)](#RED.projects.getRemotes) ⇒ <code>Promise.&lt;Object&gt;</code>
    * [.addRemote(opts)](#RED.projects.addRemote) ⇒ <code>Promise.&lt;Object&gt;</code>
    * [.removeRemote(opts)](#RED.projects.removeRemote) ⇒ <code>Promise.&lt;Object&gt;</code>
    * [.updateRemote(opts)](#RED.projects.updateRemote) ⇒ <code>Promise.&lt;Object&gt;</code>
    * [.pull(opts)](#RED.projects.pull) ⇒ <code>Promise.&lt;Object&gt;</code>
    * [.push(opts)](#RED.projects.push) ⇒ <code>Promise.&lt;Object&gt;</code>


* * *

<a name="RED.projects.listProjects"></a>

#### projects.listProjects(opts) ⇒ <code>Promise.&lt;Object&gt;</code>
List projects known to the runtime

**Kind**: static method of [<code>projects</code>](#RED.projects)  
**Returns**: <code>Promise.&lt;Object&gt;</code> - - resolves when complete  

| Param | Type | Description |
| --- | --- | --- |
| opts | <code>Object</code> |  |
| opts.user | [<code>User</code>](#User) | the user calling the api |


* * *

<a name="RED.projects.createProject"></a>

#### projects.createProject(opts) ⇒ <code>Promise.&lt;Object&gt;</code>
Create a new project

**Kind**: static method of [<code>projects</code>](#RED.projects)  
**Returns**: <code>Promise.&lt;Object&gt;</code> - - resolves when complete  

| Param | Type | Description |
| --- | --- | --- |
| opts | <code>Object</code> |  |
| opts.user | [<code>User</code>](#User) | the user calling the api |
| opts.project | <code>Object</code> | the project information |


* * *

<a name="RED.projects.initialiseProject"></a>

#### projects.initialiseProject(opts) ⇒ <code>Promise.&lt;Object&gt;</code>
Initialises an empty project

**Kind**: static method of [<code>projects</code>](#RED.projects)  
**Returns**: <code>Promise.&lt;Object&gt;</code> - - resolves when complete  

| Param | Type | Description |
| --- | --- | --- |
| opts | <code>Object</code> |  |
| opts.user | [<code>User</code>](#User) | the user calling the api |
| opts.id | <code>String</code> | the id of the project to initialise |
| opts.project | <code>Object</code> | the project information |


* * *

<a name="RED.projects.getActiveProject"></a>

#### projects.getActiveProject(opts) ⇒ <code>Promise.&lt;Object&gt;</code>
Gets the active project

**Kind**: static method of [<code>projects</code>](#RED.projects)  
**Returns**: <code>Promise.&lt;Object&gt;</code> - - the active project  

| Param | Type | Description |
| --- | --- | --- |
| opts | <code>Object</code> |  |
| opts.user | [<code>User</code>](#User) | the user calling the api |


* * *

<a name="RED.projects.setActiveProject"></a>

#### projects.setActiveProject(opts) ⇒ <code>Promise.&lt;Object&gt;</code>
**Kind**: static method of [<code>projects</code>](#RED.projects)  
**Returns**: <code>Promise.&lt;Object&gt;</code> - - resolves when complete  

| Param | Type | Description |
| --- | --- | --- |
| opts | <code>Object</code> |  |
| opts.user | [<code>User</code>](#User) | the user calling the api |
| opts.id | <code>String</code> | the id of the project to activate |


* * *

<a name="RED.projects.getProject"></a>

#### projects.getProject(opts) ⇒ <code>Promise.&lt;Object&gt;</code>
Gets a projects metadata

**Kind**: static method of [<code>projects</code>](#RED.projects)  
**Returns**: <code>Promise.&lt;Object&gt;</code> - - the project metadata  

| Param | Type | Description |
| --- | --- | --- |
| opts | <code>Object</code> |  |
| opts.user | [<code>User</code>](#User) | the user calling the api |
| opts.id | <code>String</code> | the id of the project to get |


* * *

<a name="RED.projects.updateProject"></a>

#### projects.updateProject(opts) ⇒ <code>Promise.&lt;Object&gt;</code>
Updates the metadata of an existing project

**Kind**: static method of [<code>projects</code>](#RED.projects)  
**Returns**: <code>Promise.&lt;Object&gt;</code> - - resolves when complete  

| Param | Type | Description |
| --- | --- | --- |
| opts | <code>Object</code> |  |
| opts.user | [<code>User</code>](#User) | the user calling the api |
| opts.id | <code>String</code> | the id of the project to update |
| opts.project | <code>Object</code> | the project information |


* * *

<a name="RED.projects.deleteProject"></a>

#### projects.deleteProject(opts) ⇒ <code>Promise.&lt;Object&gt;</code>
Deletes a project

**Kind**: static method of [<code>projects</code>](#RED.projects)  
**Returns**: <code>Promise.&lt;Object&gt;</code> - - resolves when complete  

| Param | Type | Description |
| --- | --- | --- |
| opts | <code>Object</code> |  |
| opts.user | [<code>User</code>](#User) | the user calling the api |
| opts.id | <code>String</code> | the id of the project to update |


* * *

<a name="RED.projects.getStatus"></a>

#### projects.getStatus(opts) ⇒ <code>Promise.&lt;Object&gt;</code>
Gets current git status of a project

**Kind**: static method of [<code>projects</code>](#RED.projects)  
**Returns**: <code>Promise.&lt;Object&gt;</code> - - the project status  

| Param | Type | Description |
| --- | --- | --- |
| opts | <code>Object</code> |  |
| opts.user | [<code>User</code>](#User) | the user calling the api |
| opts.id | <code>String</code> | the id of the project |
| opts.remote | <code>Boolean</code> | whether to include status of remote repos |


* * *

<a name="RED.projects.getBranches"></a>

#### projects.getBranches(opts) ⇒ <code>Promise.&lt;Object&gt;</code>
Get a list of local branches

**Kind**: static method of [<code>projects</code>](#RED.projects)  
**Returns**: <code>Promise.&lt;Object&gt;</code> - - a list of the local branches  

| Param | Type | Description |
| --- | --- | --- |
| opts | <code>Object</code> |  |
| opts.user | [<code>User</code>](#User) | the user calling the api |
| opts.id | <code>String</code> | the id of the project |
| opts.remote | <code>Boolean</code> | whether to return remote branches (true) or local (false) |


* * *

<a name="RED.projects.getBranchStatus"></a>

#### projects.getBranchStatus(opts) ⇒ <code>Promise.&lt;Object&gt;</code>
Gets the status of a branch

**Kind**: static method of [<code>projects</code>](#RED.projects)  
**Returns**: <code>Promise.&lt;Object&gt;</code> - - the status of the branch  

| Param | Type | Description |
| --- | --- | --- |
| opts | <code>Object</code> |  |
| opts.user | [<code>User</code>](#User) | the user calling the api |
| opts.id | <code>String</code> | the id of the project |
| opts.branch | <code>String</code> | the name of the branch |


* * *

<a name="RED.projects.setBranch"></a>

#### projects.setBranch(opts) ⇒ <code>Promise.&lt;Object&gt;</code>
Sets the current local branch

**Kind**: static method of [<code>projects</code>](#RED.projects)  
**Returns**: <code>Promise.&lt;Object&gt;</code> - - resolves when complete  

| Param | Type | Description |
| --- | --- | --- |
| opts | <code>Object</code> |  |
| opts.user | [<code>User</code>](#User) | the user calling the api |
| opts.id | <code>String</code> | the id of the project |
| opts.branch | <code>String</code> | the name of the branch |
| opts.create | <code>Boolean</code> | whether to create the branch if it doesn't exist |


* * *

<a name="RED.projects.deleteBranch"></a>

#### projects.deleteBranch(opts) ⇒ <code>Promise.&lt;Object&gt;</code>
Deletes a branch

**Kind**: static method of [<code>projects</code>](#RED.projects)  
**Returns**: <code>Promise.&lt;Object&gt;</code> - - resolves when complete  

| Param | Type | Description |
| --- | --- | --- |
| opts | <code>Object</code> |  |
| opts.user | [<code>User</code>](#User) | the user calling the api |
| opts.id | <code>String</code> | the id of the project |
| opts.branch | <code>String</code> | the name of the branch |
| opts.force | <code>Boolean</code> | whether to force delete |


* * *

<a name="RED.projects.commit"></a>

#### projects.commit(opts) ⇒ <code>Promise.&lt;Object&gt;</code>
Commits the current staged files

**Kind**: static method of [<code>projects</code>](#RED.projects)  
**Returns**: <code>Promise.&lt;Object&gt;</code> - - resolves when complete  

| Param | Type | Description |
| --- | --- | --- |
| opts | <code>Object</code> |  |
| opts.user | [<code>User</code>](#User) | the user calling the api |
| opts.id | <code>String</code> | the id of the project |
| opts.message | <code>String</code> | the message to associate with the commit |


* * *

<a name="RED.projects.getCommit"></a>

#### projects.getCommit(opts) ⇒ <code>Promise.&lt;Object&gt;</code>
Gets the details of a single commit

**Kind**: static method of [<code>projects</code>](#RED.projects)  
**Returns**: <code>Promise.&lt;Object&gt;</code> - - the commit details  

| Param | Type | Description |
| --- | --- | --- |
| opts | <code>Object</code> |  |
| opts.user | [<code>User</code>](#User) | the user calling the api |
| opts.id | <code>String</code> | the id of the project |
| opts.sha | <code>String</code> | the sha of the commit to return |


* * *

<a name="RED.projects.getCommits"></a>

#### projects.getCommits(opts) ⇒ <code>Promise.&lt;Array&gt;</code>
Gets the commit history of the project

**Kind**: static method of [<code>projects</code>](#RED.projects)  
**Returns**: <code>Promise.&lt;Array&gt;</code> - - an array of commits  

| Param | Type | Description |
| --- | --- | --- |
| opts | <code>Object</code> |  |
| opts.user | [<code>User</code>](#User) | the user calling the api |
| opts.id | <code>String</code> | the id of the project |
| opts.limit | <code>String</code> | limit how many to return |
| opts.before | <code>String</code> | id of the commit to work back from |


* * *

<a name="RED.projects.abortMerge"></a>

#### projects.abortMerge(opts) ⇒ <code>Promise.&lt;Object&gt;</code>
Abort an in-progress merge

**Kind**: static method of [<code>projects</code>](#RED.projects)  
**Returns**: <code>Promise.&lt;Object&gt;</code> - - resolves when complete  

| Param | Type | Description |
| --- | --- | --- |
| opts | <code>Object</code> |  |
| opts.user | [<code>User</code>](#User) | the user calling the api |
| opts.id | <code>String</code> | the id of the project |


* * *

<a name="RED.projects.resolveMerge"></a>

#### projects.resolveMerge(opts) ⇒ <code>Promise.&lt;Object&gt;</code>
Resolves a merge conflict

**Kind**: static method of [<code>projects</code>](#RED.projects)  
**Returns**: <code>Promise.&lt;Object&gt;</code> - - resolves when complete  

| Param | Type | Description |
| --- | --- | --- |
| opts | <code>Object</code> |  |
| opts.user | [<code>User</code>](#User) | the user calling the api |
| opts.id | <code>String</code> | the id of the project |
| opts.path | <code>String</code> | the path of the file being merged |
| opts.resolutions | <code>String</code> | how to resolve the merge conflict |


* * *

<a name="RED.projects.getFiles"></a>

#### projects.getFiles(opts) ⇒ <code>Promise.&lt;Object&gt;</code>
Gets a listing of the files in the project

**Kind**: static method of [<code>projects</code>](#RED.projects)  
**Returns**: <code>Promise.&lt;Object&gt;</code> - - the file listing  

| Param | Type | Description |
| --- | --- | --- |
| opts | <code>Object</code> |  |
| opts.user | [<code>User</code>](#User) | the user calling the api |
| opts.id | <code>String</code> | the id of the project |


* * *

<a name="RED.projects.getFile"></a>

#### projects.getFile(opts) ⇒ <code>Promise.&lt;String&gt;</code>
Gets the contents of a file

**Kind**: static method of [<code>projects</code>](#RED.projects)  
**Returns**: <code>Promise.&lt;String&gt;</code> - - the content of the file  

| Param | Type | Description |
| --- | --- | --- |
| opts | <code>Object</code> |  |
| opts.user | [<code>User</code>](#User) | the user calling the api |
| opts.id | <code>String</code> | the id of the project |
| opts.path | <code>String</code> | the path of the file |
| opts.tree | <code>String</code> | the version control tree to use |


* * *

<a name="RED.projects.stageFile"></a>

#### projects.stageFile(opts) ⇒ <code>Promise.&lt;Object&gt;</code>
**Kind**: static method of [<code>projects</code>](#RED.projects)  
**Returns**: <code>Promise.&lt;Object&gt;</code> - - resolves when complete  

| Param | Type | Description |
| --- | --- | --- |
| opts | <code>Object</code> |  |
| opts.user | [<code>User</code>](#User) | the user calling the api |
| opts.id | <code>String</code> | the id of the project |
| opts.path | <code>String</code> \| <code>Array</code> | the path of the file, or an array of paths |


* * *

<a name="RED.projects.unstageFile"></a>

#### projects.unstageFile(opts) ⇒ <code>Promise.&lt;Object&gt;</code>
**Kind**: static method of [<code>projects</code>](#RED.projects)  
**Returns**: <code>Promise.&lt;Object&gt;</code> - - resolves when complete  

| Param | Type | Description |
| --- | --- | --- |
| opts | <code>Object</code> |  |
| opts.user | [<code>User</code>](#User) | the user calling the api |
| opts.id | <code>String</code> | the id of the project |
| opts.path | <code>String</code> | the path of the file. If not set, all staged files are unstaged |


* * *

<a name="RED.projects.revertFile"></a>

#### projects.revertFile(opts) ⇒ <code>Promise.&lt;Object&gt;</code>
Reverts changes to a file back to its commited version

**Kind**: static method of [<code>projects</code>](#RED.projects)  
**Returns**: <code>Promise.&lt;Object&gt;</code> - - resolves when complete  

| Param | Type | Description |
| --- | --- | --- |
| opts | <code>Object</code> |  |
| opts.user | [<code>User</code>](#User) | the user calling the api |
| opts.id | <code>String</code> | the id of the project |
| opts.path | <code>String</code> | the path of the file |


* * *

<a name="RED.projects.getFileDiff"></a>

#### projects.getFileDiff(opts) ⇒ <code>Promise.&lt;Object&gt;</code>
Get the diff of a file

**Kind**: static method of [<code>projects</code>](#RED.projects)  
**Returns**: <code>Promise.&lt;Object&gt;</code> - - the requested diff  

| Param | Type | Description |
| --- | --- | --- |
| opts | <code>Object</code> |  |
| opts.user | [<code>User</code>](#User) | the user calling the api |
| opts.id | <code>String</code> | the id of the project |
| opts.path | <code>String</code> | the path of the file |
| opts.type | <code>String</code> | the type of diff |


* * *

<a name="RED.projects.getRemotes"></a>

#### projects.getRemotes(opts) ⇒ <code>Promise.&lt;Object&gt;</code>
Gets a list of the project remotes

**Kind**: static method of [<code>projects</code>](#RED.projects)  
**Returns**: <code>Promise.&lt;Object&gt;</code> - - a list of project remotes  

| Param | Type | Description |
| --- | --- | --- |
| opts | <code>Object</code> |  |
| opts.user | [<code>User</code>](#User) | the user calling the api |
| opts.id | <code>String</code> | the id of the project |


* * *

<a name="RED.projects.addRemote"></a>

#### projects.addRemote(opts) ⇒ <code>Promise.&lt;Object&gt;</code>
**Kind**: static method of [<code>projects</code>](#RED.projects)  
**Returns**: <code>Promise.&lt;Object&gt;</code> - - resolves when complete  

| Param | Type | Description |
| --- | --- | --- |
| opts | <code>Object</code> |  |
| opts.user | [<code>User</code>](#User) | the user calling the api |
| opts.id | <code>String</code> | the id of the project |
| opts.remote | <code>Object</code> | the remote metadata |
| opts.remote.name | <code>String</code> | the name of the remote |
| opts.remote.url | <code>String</code> | the url of the remote |


* * *

<a name="RED.projects.removeRemote"></a>

#### projects.removeRemote(opts) ⇒ <code>Promise.&lt;Object&gt;</code>
Remove a project remote

**Kind**: static method of [<code>projects</code>](#RED.projects)  
**Returns**: <code>Promise.&lt;Object&gt;</code> - - resolves when complete  

| Param | Type | Description |
| --- | --- | --- |
| opts | <code>Object</code> |  |
| opts.user | [<code>User</code>](#User) | the user calling the api |
| opts.id | <code>String</code> | the id of the project |
| opts.remote | <code>String</code> | the name of the remote |


* * *

<a name="RED.projects.updateRemote"></a>

#### projects.updateRemote(opts) ⇒ <code>Promise.&lt;Object&gt;</code>
**Kind**: static method of [<code>projects</code>](#RED.projects)  
**Returns**: <code>Promise.&lt;Object&gt;</code> - - resolves when complete  

| Param | Type | Description |
| --- | --- | --- |
| opts | <code>Object</code> |  |
| opts.user | [<code>User</code>](#User) | the user calling the api |
| opts.id | <code>String</code> | the id of the project |
| opts.remote | <code>Object</code> | the remote metadata |
| opts.remote.name | <code>String</code> | the name of the remote |


* * *

<a name="RED.projects.pull"></a>

#### projects.pull(opts) ⇒ <code>Promise.&lt;Object&gt;</code>
Pull changes from the remote

**Kind**: static method of [<code>projects</code>](#RED.projects)  
**Returns**: <code>Promise.&lt;Object&gt;</code> - - resolves when complete  

| Param | Type | Description |
| --- | --- | --- |
| opts | <code>Object</code> |  |
| opts.user | [<code>User</code>](#User) | the user calling the api |


* * *

<a name="RED.projects.push"></a>

#### projects.push(opts) ⇒ <code>Promise.&lt;Object&gt;</code>
Push changes to a remote

**Kind**: static method of [<code>projects</code>](#RED.projects)  
**Returns**: <code>Promise.&lt;Object&gt;</code> - - resolves when complete  

| Param | Type | Description |
| --- | --- | --- |
| opts | <code>Object</code> |  |
| opts.user | [<code>User</code>](#User) | the user calling the api |
| opts.id | <code>String</code> | the id of the project |
| opts.remote | <code>String</code> | the name of the remote |
| opts.track | <code>String</code> | whether to set the remote as the upstream |


* * *

<a name="RED.settings"></a>

### RED.settings : <code>object</code>
**Kind**: static namespace of [<code>RED</code>](#RED)  

* [.settings](#RED.settings) : <code>object</code>
    * [.getRuntimeSettings(opts)](#RED.settings.getRuntimeSettings) ⇒ <code>Promise.&lt;Object&gt;</code>
    * [.getUserSettings(opts)](#RED.settings.getUserSettings) ⇒ <code>Promise.&lt;Object&gt;</code>
    * [.updateUserSettings(opts)](#RED.settings.updateUserSettings) ⇒ <code>Promise.&lt;Object&gt;</code>
    * [.getUserKeys(opts)](#RED.settings.getUserKeys) ⇒ <code>Promise.&lt;Object&gt;</code>
    * [.getUserKey(opts)](#RED.settings.getUserKey) ⇒ <code>Promise.&lt;String&gt;</code>
    * [.generateUserKey(opts)](#RED.settings.generateUserKey) ⇒ <code>Promise.&lt;String&gt;</code>
    * [.removeUserKey(opts)](#RED.settings.removeUserKey) ⇒ <code>Promise</code>


* * *

<a name="RED.settings.getRuntimeSettings"></a>

#### settings.getRuntimeSettings(opts) ⇒ <code>Promise.&lt;Object&gt;</code>
Gets the runtime settings object

**Kind**: static method of [<code>settings</code>](#RED.settings)  
**Returns**: <code>Promise.&lt;Object&gt;</code> - - the runtime settings  

| Param | Type | Description |
| --- | --- | --- |
| opts | <code>Object</code> |  |
| opts.user | [<code>User</code>](#User) | the user calling the api |


* * *

<a name="RED.settings.getUserSettings"></a>

#### settings.getUserSettings(opts) ⇒ <code>Promise.&lt;Object&gt;</code>
Gets an individual user's settings object

**Kind**: static method of [<code>settings</code>](#RED.settings)  
**Returns**: <code>Promise.&lt;Object&gt;</code> - - the user settings  

| Param | Type | Description |
| --- | --- | --- |
| opts | <code>Object</code> |  |
| opts.user | [<code>User</code>](#User) | the user calling the api |


* * *

<a name="RED.settings.updateUserSettings"></a>

#### settings.updateUserSettings(opts) ⇒ <code>Promise.&lt;Object&gt;</code>
Updates an individual user's settings object.

**Kind**: static method of [<code>settings</code>](#RED.settings)  
**Returns**: <code>Promise.&lt;Object&gt;</code> - - the user settings  

| Param | Type | Description |
| --- | --- | --- |
| opts | <code>Object</code> |  |
| opts.user | [<code>User</code>](#User) | the user calling the api |
| opts.settings | <code>Object</code> | the updates to the user settings |


* * *

<a name="RED.settings.getUserKeys"></a>

#### settings.getUserKeys(opts) ⇒ <code>Promise.&lt;Object&gt;</code>
Gets a list of a user's ssh keys

**Kind**: static method of [<code>settings</code>](#RED.settings)  
**Returns**: <code>Promise.&lt;Object&gt;</code> - - the user's ssh keys  

| Param | Type | Description |
| --- | --- | --- |
| opts | <code>Object</code> |  |
| opts.user | [<code>User</code>](#User) | the user calling the api |


* * *

<a name="RED.settings.getUserKey"></a>

#### settings.getUserKey(opts) ⇒ <code>Promise.&lt;String&gt;</code>
Gets a user's ssh public key

**Kind**: static method of [<code>settings</code>](#RED.settings)  
**Returns**: <code>Promise.&lt;String&gt;</code> - - the user's ssh public key  

| Param | Type | Description |
| --- | --- | --- |
| opts | <code>Object</code> |  |
| opts.user | [<code>User</code>](#User) | the user calling the api |
| opts.id | [<code>User</code>](#User) | the id of the key to return |


* * *

<a name="RED.settings.generateUserKey"></a>

#### settings.generateUserKey(opts) ⇒ <code>Promise.&lt;String&gt;</code>
Generates a new ssh key pair

**Kind**: static method of [<code>settings</code>](#RED.settings)  
**Returns**: <code>Promise.&lt;String&gt;</code> - - the id of the generated key  

| Param | Type | Description |
| --- | --- | --- |
| opts | <code>Object</code> |  |
| opts.user | [<code>User</code>](#User) | the user calling the api |
| opts.name | [<code>User</code>](#User) | the id of the key to return |
| opts.password | [<code>User</code>](#User) | (optional) the password for the key pair |
| opts.comment | [<code>User</code>](#User) | (option) a comment to associate with the key pair |
| opts.size | [<code>User</code>](#User) | (optional) the size of the key. Default: 2048 |


* * *

<a name="RED.settings.removeUserKey"></a>

#### settings.removeUserKey(opts) ⇒ <code>Promise</code>
Deletes a user's ssh key pair

**Kind**: static method of [<code>settings</code>](#RED.settings)  
**Returns**: <code>Promise</code> - - resolves when deleted  

| Param | Type | Description |
| --- | --- | --- |
| opts | <code>Object</code> |  |
| opts.user | [<code>User</code>](#User) | the user calling the api |
| opts.id | [<code>User</code>](#User) | the id of the key to delete |


* * *

<a name="RED.isStarted"></a>

### RED.isStarted(opts) ⇒ <code>Promise.&lt;Boolean&gt;</code>
Returns whether the runtime is started

**Kind**: static method of [<code>RED</code>](#RED)  
**Returns**: <code>Promise.&lt;Boolean&gt;</code> - - whether the runtime is started  

| Param | Type | Description |
| --- | --- | --- |
| opts | <code>Object</code> |  |
| opts.user | [<code>User</code>](#User) | the user calling the api |


* * *

<a name="RED.version"></a>

### RED.version(opts) ⇒ <code>Promise.&lt;String&gt;</code>
Returns version number of the runtime

**Kind**: static method of [<code>RED</code>](#RED)  
**Returns**: <code>Promise.&lt;String&gt;</code> - - the runtime version number  

| Param | Type | Description |
| --- | --- | --- |
| opts | <code>Object</code> |  |
| opts.user | [<code>User</code>](#User) | the user calling the api |


* * *

<a name="CommsConnection"></a>

## CommsConnection : <code>object</code>
**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| session | <code>string</code> | a unique session identifier |
| user | <code>Object</code> | the user associated with the connection |
| send | <code>function</code> | publish a message to the connection |


* * *

<a name="Flows"></a>

## Flows : <code>object</code>
**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| rev | <code>string</code> | the flow revision identifier |
| flows | <code>Array</code> | the flow configuration, an array of node configuration objects |


* * *

<a name="Flow"></a>

## Flow : <code>object</code>
**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| id | <code>string</code> | the flow identifier |
| label | <code>string</code> | a label for the flow |
| nodes | <code>Array</code> | an array of node configuration objects |


* * *

<a name="User"></a>

## User : <code>object</code>
A user accessing the API

**Kind**: global typedef  

* * *

