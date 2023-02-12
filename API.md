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

## [Plugin Options](https://github.com/hvlxh/LeafMCBE/blob/master/src/base/BasePlugin.d.ts)
- name: string;
- version: [number, number, number];
- srvVersion: [number, number, number];

## [Plugin Events](https://github.com/hvlxh/LeafMCBE/blob/master/src/base/BasePlugin.d.ts)

### On Plugin Enable
- Name: onEnable
- Arguments: ()

### On Plugin Disable
- Name: onDisable
- Arguments: ()

### On Player Pre-Join
- Name: onPlayerPreJoin
- Arguments: (player: [Player](https://github.com/hvlxh/LeafMCBE/blob/master/src/api/Player.js))

### On Player Join
- Name: onPlayerJoin
- Arguments: (player: [Player](https://github.com/hvlxh/LeafMCBE/blob/master/src/api/Player.js))

### On Player Leave
- Name: onPlayerLeave
- Arguments: (player: [Player](https://github.com/hvlxh/LeafMCBE/blob/master/src/api/Player.js))

### On Player Having All Rps
- Name: onPlayerHavingAllRps
- Arguments: (player: [Player](https://github.com/hvlxh/LeafMCBE/blob/master/src/api/Player.js))

### On Player Refused Rps
- Name: onPlayerRefusedRps
- Arguments: (player: [Player](https://github.com/hvlxh/LeafMCBE/blob/master/src/api/Player.js))

### On Player Installed Rps
- Name: onPlayerInstalledRps
- Arguments: (player: [Player](https://github.com/hvlxh/LeafMCBE/blob/master/src/api/Player.js))

## Plugin Command
### Usage
Importing the Command file, `import Command from "../../../src/plugins/Command.js";`
```js
on enable function...
const cmd = new Command({
      name: "leave",
      description: "Left message",
      aliases: ["left"],
      args: {
        min: 1,
        max: 1,
      },
      arguments: [
        {
          name: "name",
          type: "wildcard_target",
          optional: false,
        },
      ],
});

cmd.run = () => {
      this.api.getLogger().info("[Command] wOW");
};

cmd.runAsPlayer = () => {
      this.api.getLogger().info("[Command] wOW");
};

cmd.execute();
```
Full code would be like this:
```js
import { Base } from "../../../src/base/BasePlugin.js";
import Colors from "../../../src/api/Colors.js";
import Command from "../../../src/plugins/Command.js";

class Welcomer extends Base {
  constructor() {
    super({
      name: "Welcomer",
      version: [1, 0, 0],
      srvVersion: [1, 19, 50],
    });
  }

  onEnable() {
    this.api.getLogger().info("The plugin had been enabled");

    const cmd = new Command({
      name: "leave",
      description: "Left message",
      aliases: ["left"],
      args: {
        min: 1,
        max: 1,
      },
      arguments: [
        {
          name: "name",
          type: "wildcard_target",
          optional: false,
        },
      ],
    });

    cmd.run = () => {
      this.api.getLogger().info("[Command] wOW");
    };

    cmd.runAsPlayer = () => {
      this.api.getLogger().info("[Command] wOW");
    };

    cmd.execute();
  }

  /**
   *
   * @param {import('../../../src/api/Player.js').default} player
   */
  onPlayerJoin(player) {
    this.api.getServer().broadcast(Colors.yellow(`${player.username} joined`));
  }

  /**
   *
   * @param {import('../../../src/api/Player.js').default} player
   */
  onPlayerLeave(player) {
    this.api.getServer().broadcast(Colors.yellow(`${player.username} left`));
  }
}

export default Welcomer;
```
#### [Plugin Command Options](https://github.com/hvlxh/LeafMCBE/blob/master/src/plugins/Command.d.ts)
name: `string`;<br>
type:
    `"int"
    | "float"
    | "value"
    | "wildcard_int"
    | "wildcard_target"
    | "operator"
    | "command_operator"
    | "target"
    | "file_path"
    | "integer_range"
    | "equipment_slots"
    | "string"
    | "block_position"
    | "position"
    | "message"
    | "raw_text"
    | "json"
    | "block_states"
    | "command"`;<br>
optional?: `boolean`;<br>

#### Plugin Command Run (Console)
function(args: `string[]`) => void

#### Plugin Command Run As Player
function(args: `string[]`) => void

## [Plugin API](https://github.com/hvlxh/LeafMCBE/blob/master/src/plugins/API.d.ts)
1. getServer: [Server](https://github.com/hvlxh/LeafMCBE/blob/master/src/Server.d.ts)
2. getLogger: [Logger](https://github.com/hvlxh/LeafMCBE/blob/master/src/console/Logger.d.ts)