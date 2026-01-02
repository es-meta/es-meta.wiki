This document explains how to update Unicode version in ESMeta.


## Update of `unicode-gen`

First, you need to update [`es-meta/unicode-gen`](https://github.com/es-meta/unicode-gen).

1. Clone the repo.
1. Add the new Unicode versions to `dependencies` in the `package.json` file.
   For example, if the new versions are `15.0.0` and `15.1.0`, you need to add two npm packages as follows:
   ```json
   {
     ...
     "dependencies": {
       ...
       "@unicode/unicode-15.0.0": "^1.5.2",
       "@unicode/unicode-15.1.0": "^1.5.2",
       ...
     }
     ...
   }
   ```
1. Change the version in `package.json` (Only minor version update):
   ```json
   {
     ...
     "version": "1.1.0"
     ...
   }
   ```
1. Add new versions to `data.js`.
1. Update examples in `REAMDE.md` file and `args.js`.
1. Build and check the update is valid:
   ```bash
   npm run build
   ./bin/unicode-gen.js help
   ./bin/unicode-gen.js -u 15.1.0 -p ID_Start -o id_start.json
   ```
1. Commit all the changes.
1. Add a new tag and push it to the remote:
   ```bash
   git tag v1.1.0
   git push --tag origin v1.1.0
   ```
1. Login npm:
   ```bash
   npm login
   ```
   (It requires the authority. Please contact [@jhnaldo](https://github.com/jhnaldo)
1. Release this repo:
   ```bash
   npm run release
   ```

## Update of Resources

1. Install the `unicode-gen`:
   ```bash
   npm install -g @es-meta/unicode-gen
   ```
1. Enter the resource directory for Unicode:
   ```bash
   cd $ESMETA_HOME/src/main/resources/unicode
   ```
1. Generate unicode raw data for `ID_Start` and `ID_Continue`:
   ```
   unicode-gen -u 15.1.0 -p ID_Start -o ID_Start_15.1.0.json
   unicode-gen -u 15.1.0 -p ID_Continue -o ID_Continue_15.1.0.json
   ```
1. Update the `$ESMETA_HOME/src/main/scala/esmeta/parser/Unicode.scala` file:
   ```scala
   val RECENT_VERSION = "15.1.0"
   ```