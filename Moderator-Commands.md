Commands here are only usable by the server owner and those on the moderator list.

* [!ban](https://github.com/Madobe/shimapan/wiki/Moderator-Commands#ban)
* [!com](Custom-Commands)
* [!kick](https://github.com/Madobe/shimapan/wiki/Moderator-Commands#kick)
* [!mute](https://github.com/Madobe/shimapan/wiki/Moderator-Commands#mute)
* [!punish](https://github.com/Madobe/shimapan/wiki/Moderator-Commands#punish)
* [!role](https://github.com/Madobe/shimapan/wiki/Moderator-Commands#role)
* [!unban](https://github.com/Madobe/shimapan/wiki/Moderator-Commands#unban)
* [!unmute](https://github.com/Madobe/shimapan/wiki/Moderator-Commands#unmute)
* [!unpunish](https://github.com/Madobe/shimapan/wiki/Moderator-Commands#unpunish)
* [!user](https://github.com/Madobe/shimapan/wiki/Moderator-Commands#user)

## !ban

Bans the mentioned user from the server. Discord stores a list of these bans in the server settings.

`!ban <user> <days>`

* `<user>` This can be the person's username with or without discriminator, a mention or their ID.
* `<days>` The amount of message history from the banned individual to delete. Default is 0 (no deletions).

## !kick

Kicks a user from the server. The kicked user can rejoin the server via an invite link.

`!kick <user>`

* `<user>` This can be the person's username with or without discriminator, a mention or their ID.

## !mute

Mutes the selected user by adding the role set with `!set mute_role <role>` to them.

`!mute <user> for <time> for <reason>`

* `<user>` This can be the person's username with or without discriminator, a mention or their ID.
* `<time>` An alphanumeric indication of time. If no time unit is passed with it, it will default to seconds. The time units are parsed as `s = seconds`, `m = minutes`, `h = hours`, `d = days`. No other time units are available and word versions (eg. `2 minutes`) will register as seconds.
* `<reason>` Optional argument that adds a reason for the mute. Currently does nothing and defaults internally to "No reason specified" if not given.

## !punish

Punishes the selected user by adding the role set with `!set punish_role <role>` to them.

`!punish <user> for <time> for <reason>`

* `<user>` This can be the person's username with or without discriminator, a mention or their ID.
* `<time>` An alphanumeric indication of time. If no time unit is passed with it, it will default to seconds. The time units are parsed as `s = seconds`, `m = minutes`, `h = hours`, `d = days`. No other time units are available and word versions (eg. `2 minutes`) will register as seconds.
* `<reason>` Optional argument that adds a reason for the mute. Currently does nothing and defaults internally to "No reason specified" if not given.

## !role

Gets the role ID for the role whose name is given.

`!role <name>`

* `<name>` The name of the role to search up.

## !unban

Lifts the ban from a user. The user will still have to reconnect via an instant invite link.

`!unban <user>`

* `<user>` This can be the person's username with or without discriminator, a mention or their ID.

## !unmute

Removes the role specified by `!set mute_role <role>` from the given user.

`!unmute <user>`

* `<user>` This can be the person's username with or without discriminator, a mention or their ID.

## !unpunish

Removes the role specified by `!set punish_role <role>` from the given user.

`!unpunish <user>`

* `<user>` This can be the person's username with or without discriminator, a mention or their ID.

## !user

Gets the ID for the specified user.

`!user <user>`

* `<user>` This can be the person's username with or without discriminator, a mention or their ID.