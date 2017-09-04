_**This is a work in progress. The APIs described here are a mix o **_

# Description

 - A project is a set of files that represent a complete, redistributable Node-RED application.
 - The Runtime runs a single project at any one time, but the Editor provides an easy way to switch between projects.
 - A project exists locally on disk, but can be linked to a remote git repository

## Project files

Projects exist in the directory `~/.node-red/projects/`

```
.node-red/
├── node_modules
├── package.json
├── projects
│   └── my-project
│       ├── .git
│       ├── flow.json
│       ├── flow_cred.json
│       ├── package.json
│       ├── README.md
│       └── settings.json
└── settings.js
```

 - A default project consists of:
   - flow.json / flow_cred.json – the flow & credential files
   - package.json – lists any node module dependencies
   - README.md – documentation for the flow
   - settings.json – project specific settings

 - The editor will provide facilities to edit each of these files in the appropriate context.

 - TBD: A project could contain other files (such as public/html content). Should NR allows you to edit/manage them as well? We don’t want to become a generic IDE.

### `package.json`

 - The package.json file is the standard npm format.
 - It lists the npm dependencies and any other project metadata.
 - The dependencies do not get installed in the project directory – they get installed at the top level of the user directory (as they would today).

### `settings.json`

 - The settings.json file contains project specific settings. They are a subset of those available in the top-level settings.js file. TBD: exactly what settings are supported.
 - The settings file is strictly JSON. It cannot contain code as it must be reloadable without side-effects and be writeable by the runtime.
 - Introduces the concept of flow-variables:
   - Extend the existing $(ENV_VAR) support to include properties defined in the settings file.
   - This makes it easier to deploy a flow to two different environments with environment-specific flow properties.
   - TBD: describe the workflow for that.


# Design

 - Storage API
 - Admin API

## Storage API

The storage API is how the runtime persists all runtime state. It allows users to customise where/how it gets stored. That's a useful abstraction for some environments - such as in Bluemix where there is no persistent file system. But its an abstraction that complicates Projects and Version Control support.

...

## Admin API

This API is subject to change as the implementation evolves.

### `GET /projects`

Returns a list of all projects available in the editor.

```
{
   "active": "the name of the active project",
   "projects": [
        "project-a",
        "another-project"
   ]
}
```

_Notes:_ this may change to provide a bit more meta-data about each project rather than a flat list.


### `POST /projects`

Create a new project.

```
{
    "name": "my-new-project",
    "remote": {
        "url": "https://my-git-url.git"
    }
    "credentialSecret": "my-secret-key"
}
```

_Notes:_

 - if `remote` isn't specified, this is a local-only project
 - if `remote` is specified and auth is required... need to design the flows


### `GET /projects/:id`

Get a project's metadata

```
{
    "name": "my-project",
    "description": "my-project\n====\n\nA Node-RED Project\n\n",
    "dependencies": {
        "node-red-node-random": "0.0.13"
    }
}
```


### `PUT /projects/:id`

Update an existing project.

Available actions include:

 - sets the active project
 - update the credentialSecret
 - update remote repository details, including providing credentials when needed.

_Note:_ need to refine how credentials can be challenged for and provided.

#### Set active project

```
{
   "active": true
}
```

### `DELETE /projects/:id`

Delete the project

### `GET /projects/:id/files`

Get a list of project files - _subject to change with Version Control API design_

### `GET /projects/:id/files/path/to/file`

Get an individual file's contents -  - _subject to change with Version Control API design_

### `POST /projects/:id/files/path/to/file`

Update an individual file's contents -  - _subject to change with Version Control API design_




