Chatting is a critical part of the social interaction in [MineCraft](https://minecraft.net/). The default chat system is a bit too simplistic for a scalable server. The following additions will be included.

## Private Messages
Sending a message:
* `/m <player> <message>`
  * `[hoqhuuep -> <player>] <message>`

Receiving a message:
  * `[<player> -> hoqhuuep] <message>`

## Local Chat
Sending a message:
* `/l <message>`
  * `[hoqhuuep -> local] <message>`

Receiving a message:
  * `[<player> -> local] <message>`

Could possibly use [LocalChat](http://dev.bukkit.org/server-mods/localchat/).

## Party Chat
Joining a party:
* `/join <party>`
  * `[INFO] You are now a member of <party>.`

Leaving current party:
* `/leave`
  * `[INFO] You are no longer a member of <party>.`
  * `[INFO] You are not a member of any party.`

Role call:
* `/members`
  * `[INFO] Members: [1, 2, ...]`
  * `[INFO] You are not a member of any party.`

Sending a message:
* `/p <message>`
  * `[hoqhuuep -> <party>] <message>`
  * `[INFO] You are not a member of any party.`

Receiving a message:
  * `[<player> -> <party>] <message>`