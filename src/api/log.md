# log

Tools for logging to REFramework's log.

## Methods
### `log.info(text)`
### `log.warn(text)`
### `log.debug(text)`
Requires DebugView or a debugger to see this. Can also be viewed in the debug console spawned with "Spawn Debug Console" under ScriptRunner.
### `log.error(text)`
### `log.set_level(level)`
Sets the minimum log level. `level` is a string: `"info"`, `"warn"`, `"error"`, or `"debug"`. Messages below this level will not be logged.

