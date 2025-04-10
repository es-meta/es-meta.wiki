## Update Visualizer

### Update data

1. Run the following command to generate fuzz data:
   ```bash
   esmeta fuzz -fuzz:log -fuzz:cp -fuzz:k-fs=1
   ```
1. Run the following command to generate test262-test data:
   ```bash
   esmeta test262-test -test262-test:progress -test262-test:log -test262-test:concurrent=0 -test262-test:total-coverage
   ```
1. Run the following command to generate resources for [`ecma-visualizer`](https://github.com/ku-plrg/ecma-visualizer):
   ```bash
   esmeta dump-visualizer
   ```
1. Move `secIdToFuncId.json` and `secIdToFuncName.json` under `./logs/dump/visualizer` to the resource directory of [`ecma-visualizer`](https://github.com/ku-plrg/ecma-visualizer).
1. Move `test262IdToTest262.json` under `./logs/test262` to the resource directory of [`ecma-visualizer`](https://github.com/ku-plrg/ecma-visualizer).
1. Push the data under `./logs/dump/visualizer` to [`ecma-visualizer-resources`](https://github.com/ku-plrg/ecma-visualizer-resources).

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

1. Set the environment variable `VITE_ENABLED_SPEC_URL` under `.env` with all the URLs seperated by a pipe(|).
   ```.env
   VITE_ENABLED_SPEC_URL = "https://A.example.com"|"https://B.example.com"
   ```