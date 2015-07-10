
All events are emitted by `RED.events`.

| Event | Args | Description |
|-------|------|-------------|
| `nodes:change` | `{ dirty: true/false }` | The 'dirty' state of the flow has changed |
| `sidebar:resize` | | The sidebar has changed size |
| `view:selection-changed` | `{ nodes: [], link: link }` | The node selection has changed |
| `workspace:change` | `{ old: 'tab-id', workspace: 'tab-id' }` | The visible workspace tab has changed |
| `deploy` | | A flows have been deployed successfully |

