# myPluginManager
Simple bukkit plugin manager. Should work with versions 1.8.x or newer.<br>
*Congratulations, you already found version 2.0 of the plugin!*<br>
<br>
## Commands
The basic command is `/pm` and has the permission `pm.basic`.<br>
Every subcommand has the permission `pm.<command>`:
* `/pm info` - show information about a plugin
* `/pm reload` - reload a single plugin
* `/pm enable` - enable a single plugin
* `/pm disable` - disable a single plugin
* `/pm load` - load a new plugin

---

## Revival port — Paper 1.21.1

This repository is an unofficial revival fork of [LeDennis32/mypluginmanager](https://github.com/LeDennis32/mypluginmanager). The original project is no longer maintained for current servers, so it has been ported to **Paper 1.21.1** (Java 21). All credit for the original plugin goes to its original author(s). The original license and copyright notices are preserved unchanged — see `LICENSE` in this repository (license: MIT).

Current port version: **2.0-lakuna.1** — see [CHANGELOG.md](CHANGELOG.md) for the port's change history.

What changed in the port:
- Maven build added (original layout kept); Paper API 1.21.1; Java 21.
- Sources converted from Latin-1 to UTF-8; the logic is unchanged.
