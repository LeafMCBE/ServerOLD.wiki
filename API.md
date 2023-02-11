# Events 
## Usage
this code will be runable in start.js. Put it in bottom
```js
server.events.on('event', (args) => {
  # Do something...
})
```

## On Player Join
- Name: playerJoin
- Arguments: (player: [Player](https://github.com/hvlxh/LeafMCBE/blob/master/src/api/Player.js))

## On Player Leave
- Name: playerLeft
- Arguments: (player: [Player](https://github.com/hvlxh/LeafMCBE/blob/master/src/api/Player.js))

# Plugins 
## Usage
1. Create a folder in `./leaf/plugins/${folderName}/index.js`
```js
import { Base } from "../../../src/base/BasePlugin.js";

class Example extends Base {
  constructor() {
    super({
      name: "Example",
      version: [1, 0, 0],
      srvVersion: [1, 19, 50],
    });
  }

  onEnable() {
    this.api.getLogger().info("I am enabled");
  }
}

export default Example;
```

## [PluginOptions](https://github.com/hvlxh/LeafMCBE/blob/master/src/base/BasePlugin.d.ts)
- name: string;
- version: [number, number, number];
- srvVersion: [number, number, number];

## On Plugin Enable
- Name: onEnable
- Arguments: ()

## On Plugin Disable
- Name: onDisable
- Arguments: ()

## On Player Pre-Join
- Name: onPlayerPreJoin
- Arguments: (player: [Player](https://github.com/hvlxh/LeafMCBE/blob/master/src/api/Player.js))

## On Player Join
- Name: onPlayerJoin
- Arguments: (player: [Player](https://github.com/hvlxh/LeafMCBE/blob/master/src/api/Player.js))

## On Player Leave
- Name: onPlayerLeave
- Arguments: (player: [Player](https://github.com/hvlxh/LeafMCBE/blob/master/src/api/Player.js))

## On Player Having All Rps
- Name: onPlayerHavingAllRps
- Arguments: (player: [Player](https://github.com/hvlxh/LeafMCBE/blob/master/src/api/Player.js))

## On Player Refused Rps
- Name: onPlayerRefusedRps
- Arguments: (player: [Player](https://github.com/hvlxh/LeafMCBE/blob/master/src/api/Player.js))

## On Player Installed Rps
- Name: onPlayerInstalledRps
- Arguments: (player: [Player](https://github.com/hvlxh/LeafMCBE/blob/master/src/api/Player.js))