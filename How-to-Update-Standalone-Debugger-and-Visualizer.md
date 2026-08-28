## Update Standalone Debugger
![Screenshot 2025-04-23 at 23-28-21 ECMAScript Debugger](https://github.com/user-attachments/assets/6c5f29a3-6d8a-458d-a4ed-478bb00666d7)

The ESMeta Standalone Debugger is a pre-bundled, ready-to-use version of the ESMeta Debugger, including both the ESMeta Debugger Backend and the ESMeta Debugger Client in a single package. This allows end-users to run the debugger with zero setup. There’s no need to separately serve the debugger backend by running `esmeta web` locally.

Internally, this standalone version is built by:
* Pre-executing the metalanguage compiler phases (`extract`, `compile`, `build-cfg` phases) to generate required metadata in JSON format
* Compiling the debugger backend (`build-cfg`, `web` phases) to Scala.js (*.js)
* Bundling these together with the debugger client (which is a React SPA)

Once built, everything is packaged into a single deployable web application that can be hosted directly. Typically at the official website: [es-meta.github.io](https://es-meta.github.io/).

***

### Deployment Workflow
To publish a new version of the standalone debugger, follow these steps:

#### 0. Begin Standalone Debugger Build.

Start this process whenever a new standalone debugger build is needed. For instance, after finalizing an ESMeta version that supports a new ECMAScript edition (e.g., ES20XX).

#### 1. Dump Required JSON Metadata

The process of generating the required JSON metadata is already integrated into the ESMeta toolchain. Simply run the following command:
```bash
$ sbt run dump-debugger
# or 'esmeta dump-debugger' if you have the artifact built from your working branch
```
This will create all necessary JSON files under `$ESMETA_HOME/logs/dump/debugger`. Make sure you run this command from the latest commit of the Esmeta version you wish to publish - typically from the main or dev branch.

#### 2. Compile the Debugger Backend to JavaScript

##### 2-1. Rebase `scalajs` on the working branch

The esmeta repository contains a special branch named `scalajs`, which contains a **single commit** required to compile the debugger backend using Scala.js. If you’re lucky, a simple rebase (or cherry-pick, your call) onto your working branch should do the job.
```bash
$ git switch scalajs
$ git rebase dev
```

##### 2-2. ⚠️ Check Unicode Version Compatibility

Before keep going, check one important thing: **If ESMeta has upgraded its Unicode version since the last standalone build**, you’ll need to manually sync the version in the `scalajs` branch. In particular, make sure that the `RECENT_VERSION` in `Unicode.scala` matches the version used in `build.sbt`:

```scala
// parser/Unicode.scala
object Unicode {
  val RECENT_VERSION = "15.1.0"
  // ...
}
```
```sbt
// build.sbt
buildInfoKeys := {
  val UNICODE_VERSION = "15.1.0"  // This should match the RECENT_VERSION above
  // ...
}
```

##### 2-3. 🔧 Compile with Scala.js
Once everything is synced, compile the backend using:
```bash
$ sbt bundle # FYI - you may need to `reload` if you are working in sbt shell
```
This will compile the debugger backend into JavaScript using Scala.js. If you’re lucky and the build succeeds, the compiled output will be at `$ESMETA_HOME/worker/target/scala-X.Y.Z/esmeta-worker-opt/*`. Head over to Section 3 with this output.
> FYI: `$ESMETA_HOME/client` is a Git submodule pointing to the ESMeta Debugger Client repository (es-meta/esmeta-debugger-client).

If the build fails - especially with obscure errors like 'linking error' - don’t panic.

##### 2-4. Dealing with Compile Errors
If the build fails, check the compiler output and try resolving the issue. In most cases - as long as it’s not a linking error - you can fix the problem by following the error messages. These are usually due to small syntax changes, missing imports, or incompatibilities caused by changes in ESMeta that aren’t reflected in the `scalajs` branch yet. But `Linking errors` are a little different. They are specific to Scala.js, and may feel a bit tricky at first.

##### 2-5. What Is a Linking Error? (And What’s Inside the “Single Commit” from `scalajs` branch?)

A linking error usually occurs when Scala.js tries to compile code that’s incompatible with the JavaScript environment—such as code that accesses the file system, relies on JVM-only libraries, or uses top-level blocking I/O.

To help you get started, we’ll explain some of the common issues we’ve encountered when porting ESMeta to Scala.js, and how we addressed them. This should make it easier to identify and fix similar problems if they come up in future builds. Here’s what the “single commit” in the `scalajs` branch contains:

* Adds the Scala.js plugin to the project.
* Adds the BuildInfo plugin, which enables injecting file content as constants at compile-time (this replaces top-level blocking I/O that’s not allowed in Scala.js).
* Modifies Unicode.scala to read data from BuildInfo instead of reading from file.
* Modifies ManualInfo.scala (type model) similarly to use BuildInfo instead of file I/O.
* Replaces or comments out Scala.js-incompatible features, such as:
    - Access to environment variables (sys.env)
    - Use of PrintWriter
    - Use of JVM-specific libraries (e.g., jsoup, jline, StringEscapeUtils from Apache)

One of the most common causes of linking errors is PrintWriter. It’s used frequently in ESMeta for logging, so any recent logging-related additions may be the cause.

Another suspect is incompatible data structures such as `IntStream`(used by `String.toCodePoints`). The existing code has already replaced such methods with compatible alternatives like `.codePointAt`, but new usages might still cause issues.

Lastly, be cautious about version mismatches in `build.sbt` between ESMeta (`root`) and the new worker project (`worker`). If ESMeta’s dependencies have been updated, make sure they stay consistent.


#### 3. Bundle Everything Together

Now it’s time to put everything together.

As mentioned earlier, the `es-meta/esmeta-debugger-client` repository exists under `$ESMETA_HOME/client`. This repository has a dedicated branch for deployment called `standalone`. This is used instead of `main` because the build artifacts (e.g., generated files) are messy and shouldn’t clutter the main branch.

The standalone branch contains just one extra commit, which includes:
* The JSON files generated in step 1
* The .mjs file generated via Scala.js in step 2
* A small configuration change: setting the default API mode from "http" to "worker"

Switch to the `standalone` branch (and rebase it onto `main` if there have been any changes since the last deployment):
```bash
$ git switch standalone
$ git rebase main  # if needed
```

Then, copy over the generated files:
```bash
# Copy the Scala.js output to the client directory
$ rm $ESMETA_HOME/client/worker/esmeta-worker-opt/*
$ cp $ESMETA_HOME/worker/target/scala-X.Y.Z/esmeta-worker-opt/* \
     $ESMETA_HOME/client/worker/esmeta-worker-opt/

# Copy the dumped JSON files
$ rm $ESMETA_HOME/client/resources/dumps/*
$ cp $ESMETA_HOME/logs/dump/debugger/*.json \
     $ESMETA_HOME/client/resources/dumps/
```
Once everything is in place, you can build the final bundle:
```bash
# Build for root-level deployment
$ npm run build:base /

# Build for deployment under '/playground'
$ npm run build:base /playground

# Build for deployment under a specific ES edition path
$ npm run build:base /playground/es20XX
```

The final build output will be located in:
```
$ESMETA_HOME/client/dist/csr
```

#### 4. Distribute over GitHub Pages
Goto [es-meta.github.io respository](https://github.com/es-meta/es-meta.github.io) and open a PR that uploads the build output (csr/) to the deployment path you specified in step 3 (typically /playground).

## Update Visualizer

<img width="1512" alt="visualizer-release" src="https://github.com/user-attachments/assets/733403f5-03cc-4465-a773-e57d46d35180" />


### Update data

1. Run the following command to generate fuzz data:
   ```bash
   esmeta fuzz -fuzz:log -fuzz:cp -fuzz:k-fs=1
   ```
   If you want to use a prepared set of programs as the initial set, please use the following command:
   ```bash
   esmeta fuzz -fuzz:init=<progam-set-path> -fuzz:log -fuzz:cp -fuzz:k-fs=1
   ```
1. Run the following command to generate test262-test data:
   ```bash
   esmeta test262-test -test262-test:progress -test262-test:log -test262-test:concurrent=0 -test262-test:all-tests
   ```
1. Run the following command to generate resources for [`ecma-visualizer`](https://github.com/es-meta/ecma-visualizer):
   ```bash
   esmeta dump-visualizer
   ```
1. Move `secIdToFuncId.json` and `secIdToFuncName.json` under `./logs/dump/visualizer` to the resource directory of [`ecma-visualizer`](https://github.com/es-meta/ecma-visualizer).
   ```bash
   cp $ESMETA_HOME/logs/dump/visualizer/secIdToFunc.json public/resources
   ```
1. Move `test262IdToTest262.json` under `./logs/test262` to the resource directory of [`ecma-visualizer`](https://github.com/es-meta/ecma-visualizer).
   ```bash
   cp $ESMETA_HOME/logs/test262/test262IdToTest262.json public/resources
   ```
1. Update version in `package.json` file
   ```json
   {
     ...
     "version": "1.4.0",
     ...
   }
   ```
1. Update `package.json` file via the following command:
   ```bash
   npm install
   ```
1. If you update the ECMA-262 version, please update this information (e.g., 2025, 16th, and 16.0) in the `.env` file:
   ```
   ...
   VITE_TEST262_MESSAGE="ECMA Visualizer currently only supports ECMA-262 2025 (16th Edition). The current page's URL doesn’t seem to be supported."
   ...
   VITE_ENABLED_SPEC_URL = "https://tc39.es/ecma262/2025|https://262.ecma-international.org/16.0"
   ...
   ```
1. Push the data under `./logs/dump/visualizer` to [`ecma-visualizer-resources`](https://github.com/es-meta/ecma-visualizer-resources).
   You need to create a new directory depending on the version of [`ecma-visualizer`](https://github.com/es-meta/ecma-visualizer).
   For example, if the version of `ecma-visualizer` is `v1.3.1`, you need to create (or update) the directory [`1.3`](https://github.com/es-meta/ecma-visualizer-resources/tree/main/1.3).

### Update Chrome Extension

1. Log in to the `KU-PLRG` Google account.
1. Enter the [Chrome Web Store](https://chromewebstore.google.com/).
1. Click the vertical three dots on the top right and enter the `Developer Dashboard`.
1. Enter the `ECMA Visualizer`.
1. Click the `Package` tab on the left.
1. Click the `Upload a new package` button on the top right and upload the zip file of the `ecma-visualizer/.output/chrome-mv3` directory.
1. Click the `Store registration information` tab on the left.
1. Click the `Submit for review` and wait until the review is finished.

### Update supporting websites

1. Update the `matches` field under the `content_scripts` and `web_accessible_resources` section of `manifest.json`.
   ```json
   "content_scripts": [
     {
       "...": "..."
       "matches": [
         "https://*.example.com/*",
       ]
     }
   ],
   "web_accessible_resources": [
     {
       "...": "..."
       "matches": [
         "https://*.example.com/*",
       ]
     }
   ]
   ```

1. Set the environment variable `VITE_ENABLED_SPEC_URL` of `.env` with all the URLs separated by a pipe(|).
   ```.env
   VITE_ENABLED_SPEC_URL = "https://A.example.com|https://B.example.com"
   ```