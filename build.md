Building to single bundle

```bash
gapi build
```


You can find your files inside ./dist/main.js

Starting builded app

```bash
node ./dist/main.js
```

This will not build your node_modules!


## Bundling `node_modules`

```bash
gapi build --bundle-modules
```

## Building `glob` files

```bash
gapi build --glob ./my-file.ts,./my-file2.ts
```

### You can start application with bundled modules
This does not require you to build application or to install node_modules, the script will automatically resolve this situation.
```bash
gapi start --local --parcel --bundle-modules
```
