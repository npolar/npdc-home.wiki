## Shared library
All npdc-apps have a shared library in npdc-common. It is bundled and deployed by itself.

## gulpfile
For apps in production, make sure to point to a stable major version of npdc-common to avoid breakage:
```js
let config = npdcGulp.baseConfig;
config.COMMON_VERSION = '2';
npdcGulp.loadAppTasks(gulp, config);
```