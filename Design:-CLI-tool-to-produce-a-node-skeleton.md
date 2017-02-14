## Proposition

Creation of a command line utility to dynamically generate a node skeleton folder.

## Usage

`node-red-skel my-cystom-node`

## Result

```
node-red-contrib-my-custom-node
├── .gitignore
├── .jshintrc
├── README.md
├── examples
│   └── README.md
├── my-custom-node
│   ├── my-custom-node.html
│   └── my-custom-node.js
└── package.json
```

The contents of `my-custom-node.html`, `my-custom-node.js` and `package.json` reflect the project name.

Default `.gitignore` and `.jshintrc` files are created.

