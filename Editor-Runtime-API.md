This is a snap-shot of the complete HTTP and WebSocket interface between the editor and runtime.

The Authentication and Runtime API parts are already documented as part of the public API.

All URLs are relative to `settings.httpAdminRoot`, which defaults to `/`.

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
| WebSocket /comms                           |                                                          |



|                              |                                                |                                                 | 
|------------------------------|------------------------------------------------|-------------------------------------------------| 
| api/admin/flow.js            | GET /flow/:id                                  | runtime.log.audit                               | 
|                              | POST /flow                                     |                                                 | 
|                              | DELETE /flow/:id                               | runtime.nodes.getFlow(id)                       | 
|                              | PUT /flow/:id                                  | runtime.nodes.addFlow(flow)                     | 
|                              |                                                | "runtime.nodes.updateFlow(id,flow)"             | 
|                              |                                                | runtime.nodes.removeFlow(id)                    | 
| api/admin/flows.js           | GET /flows                                     | runtime.log.audit                               | 
|                              | POST /flows                                    | runtime.log.warn                                | 
|                              |                                                |                                                 | 
|                              |                                                | runtime.nodes.loadFlows                         | 
|                              |                                                | runtime.nodes.getFlows                          | 
|                              |                                                | runtime.nodes.setFlows                          | 
| api/admin/nodes.js           | GET /nodes                                     | runtime.log.audit                               | 
|                              | POST /nodes                                    |                                                 | 
|                              |                                                | runtime.nodes.disableNode                       | 
|                              | GET /\/nodes\/((@[^\/]+\/)?[^\/]+)$/           | runtime.nodes.enableNode                        | 
|                              | PUT /\/nodes\/((@[^\/]+\/)?[^\/]+)$/           | runtime.nodes.getModuleInfo                     | 
|                              | DELETE /\/nodes\/((@[^\/]+\/)?[^\/]+)$/        | runtime.nodes.getNodeConfig                     | 
|                              | GET /\/nodes\/((@[^\/]+\/)?[^\/]+)\/([^\/]+)$/ | runtime.nodes.getNodeConfigs                    | 
|                              | PUT /\/nodes\/((@[^\/]+\/)?[^\/]+)\/([^\/]+)$/ | runtime.nodes.getNodeIcons                      | 
|                              |                                                | runtime.nodes.getNodeInfo                       | 
|                              |                                                | runtime.nodes.getNodeList                       | 
|                              |                                                | runtime.nodes.installModule                     | 
|                              |                                                | runtime.nodes.uninstallModule                   | 
| api/editor/comms.js          | WS /comms                                      | runtime.log.audit                               | 
|                              |                                                | runtime.log.trace                               | 
|                              |                                                | runtime.log.warn                                | 
|                              |                                                |                                                 | 
|                              |                                                | runtime.settings.adminAuth                      | 
|                              |                                                | runtime.settings.disableEditor                  | 
|                              |                                                | runtime.settings.httpAdminRoot                  | 
|                              |                                                | runtime.settings.webSocketKeepAliveTime         | 
|                              |                                                |                                                 | 
|                              |                                                | runtime.events.on                               | 
|                              |                                                | runtime.events.removeListener                   | 
| api/editor/credentials.js    | GET /credentials/:type/:id                     | runtime.log.audit                               | 
|                              |                                                |                                                 | 
|                              |                                                | runtime.nodes.getCredentials                    | 
|                              |                                                | runtime.nodes.getCredentialDefinition           | 
| api/editor/index.js          |                                                | runtime.isStarted                               | 
|                              |                                                | runtime.i18n.registerMessageCatalogs            | 
|                              |                                                | runtime.log.error                               | 
| api/editor/library.js        | POST /library/flows\/.*/                       | runtime.log.audit                               | 
|                              | GET /library/flows\/.*/                        | runtime.log.warn                                | 
|                              | GET /library/flows                             |                                                 | 
|                              |                                                | runtime.nodes.getNodeExampleFlows               | 
|                              |                                                | runtime.nodes.getNodeExampleFlowPath            | 
|                              |                                                |                                                 | 
|                              |                                                | runtime.storage.getLibraryEntry                 | 
|                              |                                                | runtime.storage.saveLibraryEntry                | 
|                              |                                                | runtime.storage.getAllFlows                     | 
|                              |                                                | runtime.storage.getFlow                         | 
|                              |                                                | runtime.storage.saveFlow                        | 
| api/editor/locales.js        | GET /locales/nodes                             | runtime.nodes.getNodeList                       | 
|                              | GET /locales\/(.+)\/?$/                        | runtime.i18n.i                                  | 
|                              |                                                | runtime.i18n.catalog                            | 
|                              |                                                |                                                 | 
| api/editor/projects/index.js |                                                | runtime.storage.projects.abortMerge             | 
|                              |                                                | runtime.storage.projects.addRemote              | 
|                              |                                                | runtime.storage.projects.commit                 | 
|                              |                                                | runtime.storage.projects.createProject          | 
|                              |                                                | runtime.storage.projects.deleteBranch           | 
|                              |                                                | runtime.storage.projects.deleteProject          | 
|                              |                                                | runtime.storage.projects.getBranchStatus        | 
|                              |                                                | runtime.storage.projects.getBranches            | 
|                              |                                                | runtime.storage.projects.getBranches            | 
|                              |                                                | runtime.storage.projects.getCommit              | 
|                              |                                                | runtime.storage.projects.getCommits             | 
|                              |                                                | runtime.storage.projects.getFile                | 
|                              |                                                | runtime.storage.projects.getFileDiff            | 
|                              |                                                | runtime.storage.projects.getFiles               | 
|                              |                                                | runtime.storage.projects.getProject             | 
|                              |                                                | runtime.storage.projects.getRemotes             | 
|                              |                                                | runtime.storage.projects.getStatus              | 
|                              |                                                | runtime.storage.projects.initialiseProject      | 
|                              |                                                | runtime.storage.projects.listProjects           | 
|                              |                                                | runtime.storage.projects.pull                   | 
|                              |                                                | runtime.storage.projects.push                   | 
|                              |                                                | runtime.storage.projects.removeRemote           | 
|                              |                                                | runtime.storage.projects.resolveMerge           | 
|                              |                                                | runtime.storage.projects.revertFile             | 
|                              |                                                | runtime.storage.projects.setActiveProject       | 
|                              |                                                | runtime.storage.projects.setBranch              | 
|                              |                                                | runtime.storage.projects.stageFile              | 
|                              |                                                | runtime.storage.projects.stageFile              | 
|                              |                                                | runtime.storage.projects.unstageFile            | 
|                              |                                                | runtime.storage.projects.unstageFile            | 
|                              |                                                | runtime.storage.projects.updateProject          | 
|                              |                                                | runtime.storage.projects.updateRemote           | 
| api/editor/settings.js       | GET /settings                                  | runtime.log.audit                               | 
|                              | GET /settings/user                             |                                                 | 
|                              | POST /settings/user                            | runtime.nodes.getCredentialKeyType              | 
|                              |                                                | runtime.nodes.paletteEditorEnabled              | 
|                              |                                                |                                                 | 
|                              |                                                | runtime.storage.projects.getActiveProject       | 
|                              |                                                | runtime.storage.projects.flowFileExists         | 
|                              |                                                | runtime.storage.projects.getFlowFilename        | 
|                              |                                                | runtime.storage.projects.getCredentialsFilename | 
|                              |                                                | runtime.storage.projects.getGlobalGitUser       | 
|                              |                                                |                                                 | 
|                              |                                                | runtime.settings.httpNodeRoot                   | 
|                              |                                                | runtime.settings.paletteCategories              | 
|                              |                                                | runtime.settings.flowFilePretty                 | 
|                              |                                                | runtime.settings.getUserSettings                | 
|                              |                                                | runtime.settings.setUserSettings                | 
|                              |                                                |                                                 | 
| api/editor/sshkeys.js        | GET /settings/user/keys                        | runtime.storage.projects.ssh.listSSHKeys        | 
|                              | POST /settings/user/keys                       | runtime.storage.projects.ssh.getSSHKey          | 
|                              | GET /settings/user/keys/:id                    | runtime.storage.projects.ssh.generateSSHKey     | 
|                              | DELETE /settings/user/keys/:id                 | runtime.storage.projects.ssh.deleteSSHKey       | 
|                              |                                                |                                                 | 
| api/editor/theme.js          | GET /theme/*                                   | runtime.version                                 | 
|                              |                                                | runtime.settings.editorTheme                    | 
| api/editor/ui.js             | GET /                                          | runtime.nodes.getNodeIconPath                   | 
|                              | GET /[public resources]                        |                                                 | 
|                              | GET /icons                                     |                                                 | 
|                              | GET /icons/:module/:icon                       |                                                 | 
|                              | GET /icons/:scope/:module/:icon                |                                                 | 
|                              |                                                |                                                 | 
| api/auth/index.js            | GET /auth/login                                | runtime.settings.adminAuth                      | 
|                              | POST /auth/token                               | runtime.settings.httpAdminRoot                  | 
|                              | POST /auth/revoke                              | runtime.settings.editorTheme                    | 
| api/auth/strategies.js       |                                                | runtime.log.audit                               | 
|                              |                                                |                                                 | 
| api/auth/tokens.js           |                                                | runtime.storage.getSessions                     | 
|                              |                                                | runtime.storage.saveSessions                    | 

