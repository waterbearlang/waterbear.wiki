## Directory Structure

```
waterbear
├── bin
│   └── build
├── dist
├── docs
├── examples
├── languages
│   ├── arduino
│   ├── demo
│   ├── javascript
│   ├── minecraftjs
│   └── processingjs
├── lib
├── scripts
├── stylesheets
└── template
```

- `bin/`: Contains the node.js build script
- `dist/`: Concatenated files used when serving website. These get generated with the `bin/build` command.
- `examples/` - examples accessible by menu bar
- `languages/` - contains necessary data for waterbear to implement a language
- `lib/` - necessary libraries to build waterbear
- `scripts` - the heart of waterbear code
- `stylesheets` - stylesheets
- `template` - misc. html used for various pieces of waterbear