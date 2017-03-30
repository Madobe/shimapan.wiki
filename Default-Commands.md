Shimapan makes the following commands available by default:

* [!ban](https://github.com/Madobe/shimapan/wiki/Default-Commands#!ban)
* [!help](https://github.com/Madobe/shimapan/wiki/Default-Commands#!help)
* [!kick](https://github.com/Madobe/shimapan/wiki/Default-Commands#!kick)
* [!mute](https://github.com/Madobe/shimapan/wiki/Default-Commands#!mute)
* [!punish](https://github.com/Madobe/shimapan/wiki/Default-Commands#!punish)
* [!role](https://github.com/Madobe/shimapan/wiki/Default-Commands#!role)
* [!unban](https://github.com/Madobe/shimapan/wiki/Default-Commands#!unban)
* [!unmute](https://github.com/Madobe/shimapan/wiki/Default-Commands#!unmute)
* [!unpunish](https://github.com/Madobe/shimapan/wiki/Default-Commands#!unpunish)

in addition to the [custom command management commands](Custom-Commands).

The command `applyforabsence` is only available on the Aramis Clan Discord server.

### !ban

Required Permissions: BAN_MEMBERS

Bans the mentioned user from the server. Discord stores a list of these bans in the server settings.

`!ban <user>`

* `<user>` This must be a mention of the user. Neither identifiers nor user IDs will work as a substitute (though the user ID can be used as a mention in the form `<@!000000000000000000>`.

### !help

Required Permissions: NONE

Brings up help text. The text for this command is found in [lib/config/help-messages.yaml](https://github.com/Madobe/shimapan/blob/master/lib/config/help_messages.yaml).

`!help <command>`

* `<command>` Optional command name (eg. `!help ban`) that brings up more specific help information for the command specified. If not included, the generic help information is returned instead.

### !kick

Required Permissions: KICK_MEMBERS

Kicks a user from the server. The kicked user can rejoin the server via an invite link.

`!kick <user>`

* `<user>` This must be a mention of the user. Neither identifiers nor user IDs will work as a substitute (though the user ID can be used as a mention in the form `<@!000000000000000000>`.

### !mute

Required Permissions: MANAGE_ROLES

Mutes the selected user. This command requires that your server define a role called `Muted`. This role will then be applied to the user for the indicated time period.

`!mute <user> for <time> for <reason>`

* `<user>` This must be a mention of the user. Neither identifiers nor user IDs will work as a substitute (though the user ID can be used as a mention in the form `<@!000000000000000000>`.
* `<time>` An alphanumeric indication of time. If no time unit is passed with it, it will default to seconds. The time units are parsed as `s = seconds`, `m = minutes`, `h = hours`, `d = days`. No other time units are available and word versions (eg. `2 minutes`) will register as seconds.
* `<reason>` Optional argument that adds a reason for the mute. Currently does nothing and defaults internally to "No reason specified" if not given.

### !punish

Required Permissions: MANAGE_ROLES

Punishes the selected user. This command requires that your server define a role called `Shitpost`. This role will then be applied to the user for the indicated time period.

`!punish <user> for <time>`

* `<user>` This must be a mention of the user. Neither identifiers nor user IDs will work as a substitute (though the user ID can be used as a mention in the form `<@!000000000000000000>`.
* `<time>` An alphanumeric indication of time. If no time unit is passed with it, it will default to seconds. The time units are parsed as `s = seconds`, `m = minutes`, `h = hours`, `d = days`. No other time units are available and word versions (eg. `2 minutes`) will register as seconds.

### !role

Required Permissions: MANAGE_ROLES

Gets the role ID for the role name given.

`!role <name>`

* `<name>` The name of the role to search up.

### !unban

Required Permissions: BAN_MEMBERS

Lifts the ban from a user. The user will still have to reconnect via an instant invite link.

`!unban <user>`

* `<user>` This must be a mention of the user. Neither identifiers nor user IDs will work as a substitute (though the user ID can be used as a mention in the form `<@!000000000000000000>`.

### !unmute

Required Permissions: MANAGE_ROLES

Removes the `Muted` role from the given user.

`!unmute <user>`

* `<user>` This must be a mention of the user. Neither identifiers nor user IDs will work as a substitute (though the user ID can be used as a mention in the form `<@!000000000000000000>`.

### !unpunish

Required Permissions: MANAGE_ROLES

Removes the `Shitpost` role from the given user.

`!unpunish <user>`

* `<user>` This must be a mention of the user. Neither identifiers nor user IDs will work as a substitute (though the user ID can be used as a mention in the form `<@!000000000000000000>`.