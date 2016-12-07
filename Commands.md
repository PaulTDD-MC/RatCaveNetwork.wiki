Welcome to the **RatCaveNetwork** commands page!

## Commands
* [Global Commands](#global-commands-top)
* [Staff Commands](#staff-commands-top)
* [Permission Commands](#permissions-top)
 * [Utility Commands](#utility-commands-top)
 * [User Commands](#user-commands-top)
 * [Group Commands](#group-commands-top)


***

* between ( ) = required
* between [ ] = optional

## Global Commands [(top)](#commands)
| Global Commands | Command explanation | Aliases | Rank |
| ------------- |:-------:|:-----:|:-----:|
| /help (menu) [page] | Displays the help menu    | - | default |
| /chestparts | Display your amount of chestparts | cp | default |
| /cosmetics | Open the cosmetics menu   | - | default |
| /namepet | Rename your cosmetics pet | - | default |
| /friend | The main friends command  | f, friends |default |
| /party | The main parties command  | p |default |

## Staff Commands [(top)](#commands)
| Staff Commands | Command explanation | Aliases | Minimum Rank |
| ------------- |:-------:|:-----:|:-----:|
| /staffchat (text) | Chat in staff chat | sc | Builder |
| /staffchattoggle | Toggle staff chat | sctoggle | Builder |
| !(text) | Shortcut to staffchat | - | Admin |
| /kick (player) [reason] | Kick the player off RCN | - | Helper |
| /mute (player) [reason] | Mute the player on RCN | - | Helper |
| /unmute (player) | Unmute the player on RCN | - | Helper |
| /tempmute (player) (time) [reason] | Temporarly mute the player on RCN | - | Helper |
| /warn (player) [reason] | Warn the player for something he did on RCN | - | Moderator |
| /unwarn (player) | Unwarn the player on RCN | - | Moderator |
| /tempwarn (player) (time) [reason] | Temporarly warn the player for something on RCN | - | Moderator |
| /ban (player) [reason] | Ban the player permanent on RCN | - | Admin |
| /unban (player) | Unban the player on RCN | - | Moderator |
| /tempban (player) (time) [reason] | Temporarly ban the player on RCN | - | Moderator |
| /banlist | Show all banned/warned/muted players | - | Moderator |
| /glist | Show all players online on RCN | - | Moderator |
| /alert (message) | Send a message to all servers | - | Moderator |
| /server (server) | Go to the given server | - | Moderator |
| /clientstats stats | Show stats about all clients | cs stats | Admin |
| /clientstats version | Show all used versions on RCN | cs version | Admin |
| /clientstats online | Show the versions of all online players | cs online | Admin |
| /clientstats player (player) | Show the version of the given player | cs player | Admin

## Permissions [(top)](#commands)

### Utility commands [(top)](#commands)
| Command | Command description |
| :---: | :---: |
| /pex | Display help |
| /pex user (player) check (permission) | Check if the player has the permission |
| /pex users cleanup (group) [time] | Removes inactive players from the group. Time is in days (default 30) |

### User commands [(top)](#commands)
| Command | Command description |
| :---: | :---: |
| /pex users list | Lists all users |
| /pex user (user) | Show the permissions for (user) |
| /pex user (user) prefix [newprefix] | Get or set the perfix for (user) |
| /pex user (user) suffix [newsuffix] | Get or set the suffix for (user) |
| /pex user (user) delete | Remove (user) out of the database |
| /pex user (user) list [world] | List the permissions for the (user). If specefied in the specific world. |
| /pex user (user) add (permission) [world] | Add (permission) to (user). If specefied world, only in that specific world.|
| /pex user (user) remove (permission) [world] | Remove (permission) from (user). If specefied world, only in that specific world. |
| /pex user (user) timed add (permission) (time) [world] | Add (permission) to (user) for a specefied time. |
| /pex user (user) timed remove (permission) (time) [world] | Remove (permission) for (user) for a specefied time. |
| /pex user (user) group list | List al groups for (user) |
| /pex user (user) group add (group) [world] [time] | Add a group to (user) |
| /pex user (user) group set (group) [world] [time] | Set the group for the (user) |
| /pex user (user) group remove (group) [world] | Remove the group from (user) |

### Group commands [(top)](#commands)
| Command | Command description |
| :---: | :---: |
| /pex default group [world] | List the default groups for the specefied world. If world is not specefied, global default group. |
| /pex set default group (group) (true/false) [world] | Set the default group for the world. If world is not specefied, global. |
| /pex groups | List all registered groups |
| /pex group (group) prefix [newprefix] | Get or set the prefix for (group) |
| /pex group (group) suffix [newsuffix] | Get or set the suffix fro (group) |
| /pex group (gorup) create [parents] | Create (group). Specefy [parents] to set the groups it inherits from. |
| /pex group (group) delete | Remove (group) |
| /pex group (group) parents list | List the partents for (group) |
| /pex group (group) parents set (parents) | Set the parent(s) for (group). (single or comma-separated list) |
| /pex group (group) list [world] | List all (group) permissions in [world] |
| /pex group (group) add (permission) [world] | Add (permission) to (group) |
| /pex group (group) remove (permission) [world] | Remove (permission) from (group) |
| /pex group (group) timed add (permission) [time] [world] | Temporarly add (permission) to (group). Default is 30 seconds. |
| /pex group (group) timed remove (permission) [time] [world] | Temporarly remove (permission) from (group). Default is 30 seconds |
| /pex group (group) users | List all users in (group) |
| /pex group (group) user add (user) | Add (user) to (group). (Single or comma-separated list) |
| /pex group (group) user remove (user) | Remove (user) from (group). (Single or comma-separated list |

