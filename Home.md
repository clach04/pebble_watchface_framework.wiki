Welcome to the watchface_framework wiki! See https://github.com/clach04/watchface_framework for docs.

### TODO items

  * npm package support/experiment/docs for https://www.npmjs.com/package/pebble-effect-layer?mc_cid=55695a4dd5&mc_eid=4c57b5c5fc
  * Clay support once CloudPebble bug 
PBL-33672 is resolved (implemented already in https://github.com/clach04/watchface_framework/commits/clay_config_support). Android 3.12 does NOT require internet access with clay. Workarounds for PBL-33672:
      * for projects with a single js, go into settings and toggle back to concat and then back to CommonJS-style
      * rename every js file, i.e remove/delete the leading "js/"
      * delete each jscfile and then recreate/upload. The "new" files show has having no directory in the name (but if you attempt to push back to GitHub it will state there are no changes).
  * Provide BG_IMAGE without needing a GRect()
  * Check default BG color typedef works
  * include timestamps in js logging
  * simplify js code for config (share dict settings for pebble and phone) - mostly implemented
  * add option to invert display on Bluetooth disconnect
  * Support GUI layout as created in CloudPebble (see UI Editor) https://developer.pebble.com/guides/tools-and-resources/cloudpebble/
  * JS version for Rocky.js http://pebble.github.io/rockyjs/docs/#pebble-api-compatibility for faster dev iterations
      * https://github.com/clach04/rockyjs/tree/watchface_framework
      * https://github.com/clach04/rockyjs/blob/watchface_framework/examples/text/watchface_framework_js.html
      * http://cdn.rawgit.com/clach04/rockyjs/watchface_framework/examples/text/watchface_framework_js.html
