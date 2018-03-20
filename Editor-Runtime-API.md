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

|Authentication||||
|--------------------------------------------|--------------------------------------------|----------------------------------------------------------|----------------------------------------------------------|
|api/auth/index.js|GET /auth/login|Get the active authentication scheme||
|api/auth/index.js|POST /auth/token|Exchange credentials for access token||
|api/auth/index.js|POST /auth/revoke|Revoke an access token||

|Runtime API||||
|--------------------------------------------|--------------------------------------------|----------------------------------------------------------|----------------------------------------------------------|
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

|Editor API||||
|--------------------------------------------|--------------------------------------------|----------------------------------------------------------|----------------------------------------------------------|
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

|Library API||||
|--------------------------------------------|--------------------------------------------|----------------------------------------------------------|----------------------------------------------------------|
|api/editor/library.js|POST /library/flows/*||runtime.library.setEntry|
|api/editor/library.js|GET /library/flows/*||runtime.library.getEntry|
|api/editor/library.js|GET /library/flows||runtime.library.getEntries|
|api/editor/library.js|GET /library/:type/*|||
|api/editor/library.js|POST /library/:type/*|||

|Projects API||||
|--------------------------------------------|--------------------------------------------|----------------------------------------------------------|----------------------------------------------------------|
|api/editor/projects/index.js|GET /projects|List all projects|runtime.storage.projects.*|
|api/editor/projects/index.js|POST /projects|Create project|runtime.storage.projects.*|
|api/editor/projects/index.js|GET /projects/:id|Get project metadata|runtime.storage.projects.*|
|api/editor/projects/index.js|PUT /projects/:id|Update a project|runtime.storage.projects.*|
|api/editor/projects/index.js|DELETE /projects/:id|Delete project|runtime.storage.projects.*|
|api/editor/projects/index.js|GET /projects/:id/status|"Get project status - files| commit counts| branch info"|runtime.storage.projects.*|
|api/editor/projects/index.js|GET /projects/:id/files|Project file listing|runtime.storage.projects.*|
|api/editor/projects/index.js|GET /projects/:id/files/:treeish/*|Get file content in a given tree (index/stage)|runtime.storage.projects.*|
|api/editor/projects/index.js|DELETE /projects/:id/files/_/*|Revert a file (delete from the stage tree)|runtime.storage.projects.*|
|api/editor/projects/index.js|POST /projects/:id/stage/*|Stage a file|runtime.storage.projects.*|
|api/editor/projects/index.js|POST /projects/:id/stage|Stage multiple files|runtime.storage.projects.*|
|api/editor/projects/index.js|POST /projects/:id/commit|Commit changes|runtime.storage.projects.*|
|api/editor/projects/index.js|DELETE /projects/:id/stage/*|Unstage a file|runtime.storage.projects.*|
|api/editor/projects/index.js|DELETE /projects/:id/stage|Unstage multiple files|runtime.storage.projects.*|
|api/editor/projects/index.js|GET /projects/:id/diff/:type/*|Get a file diff|runtime.storage.projects.*|
|api/editor/projects/index.js|GET /projects/:id/commits|Get a list of commits|runtime.storage.projects.*|
|api/editor/projects/index.js|GET /projects/:id/commits/:sha|Get an individual commit details|runtime.storage.projects.*|
|api/editor/projects/index.js|POST /projects/:id/push/?*|Push local commits to remote|runtime.storage.projects.*|
|api/editor/projects/index.js|POST /projects/:id/pull/?*|Pull remote commits|runtime.storage.projects.*|
|api/editor/projects/index.js|DELETE /projects/:id/merge|Abort an ongoing merge|runtime.storage.projects.*|
|api/editor/projects/index.js|POST /projects/:id/resolve/*|Resolve a merge|runtime.storage.projects.*|
|api/editor/projects/index.js|GET /projects/:id/branches|Get a list of local branches|runtime.storage.projects.*|
|api/editor/projects/index.js|DELETE /projects/:id/branches/:branchName|Delete a local branch - ?force=true|runtime.storage.projects.*|
|api/editor/projects/index.js|GET /projects/:id/branches/remote|Get a list of remote branches|runtime.storage.projects.*|
|api/editor/projects/index.js|GET /projects/:id/branches/remote/*/status|Get branch status - commit counts/ahead/behind|runtime.storage.projects.*|
|api/editor/projects/index.js|POST /projects/:id/branches|Set the active local branch|runtime.storage.projects.*|
|api/editor/projects/index.js|GET /projects/:id/remotes|Get a list of remotes|runtime.storage.projects.*|
|api/editor/projects/index.js|POST /projects/:id/remotes|Add a remote|runtime.storage.projects.*|
|api/editor/projects/index.js|DELETE /projects/:id/remotes/:remoteName|Delete a remote|runtime.storage.projects.*|
|api/editor/projects/index.js|PUT /projects/:id/remotes/:remoteName|Update a remote|runtime.storage.projects.*

</details>