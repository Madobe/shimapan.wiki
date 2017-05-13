Available to all:

* [!applyforabsence](https://github.com/Madobe/shimapan/wiki/Default-Commands#applyforabsence)
* [!help](https://github.com/Madobe/shimapan/wiki/Default-Commands#help)
* [!invite](https://github.com/Madobe/shimapan/wiki/Default-Commands#invite)

Moderator-only commands:

* [!ban](https://github.com/Madobe/shimapan/wiki/Default-Commands#ban)
* [!com](Custom-Commands)
* [!kick](https://github.com/Madobe/shimapan/wiki/Default-Commands#kick)
* [!mute](https://github.com/Madobe/shimapan/wiki/Default-Commands#mute)
* [!punish](https://github.com/Madobe/shimapan/wiki/Default-Commands#punish)
* [!role](https://github.com/Madobe/shimapan/wiki/Default-Commands#role)
* [!unban](https://github.com/Madobe/shimapan/wiki/Default-Commands#unban)
* [!unmute](https://github.com/Madobe/shimapan/wiki/Default-Commands#unmute)
* [!unpunish](https://github.com/Madobe/shimapan/wiki/Default-Commands#unpunish)
* [!user](https://github.com/Madobe/shimapan/wiki/Default-Commands#)

Administrator-only commands:

* [!feed](https://github.com/Madobe/shimapan/wiki/Default-Commands#feed)
* [!mod](https://github.com/Madobe/shimapan/wiki/Default-Commands#mod)
* [!prune](https://github.com/Madobe/shimapan/wiki/Default-Commands#prune)
* [!set](https://github.com/Madobe/shimapan/wiki/Default-Commands#set)

# General-use Commands

## !applyforabsence

Writes a statement to the channel specified using `!set absence_log #channel`. Used to track people that will be excused for long absences from logging in. If no absence_log channel is set, this command does nothing.

`!applyforabsence <reason>`

## !help

Returns a link to this wiki.

`!help`

## !invite

Returns a link used to invite the bot.

`!invite`


# Admin-only Commands

## !feed

Specifies which feeds to allow or disallow. All logs are on by default. The channel this writes to is set with `!set serverlog_channel`.

    !feed modlog <option>
    !feed serverlog <option>
    !feed flush
    !feed list

Options are set via `+option` or `-option`, or `-o000000000000000000` where the `o` is the short code for the modifier and the zeroes indicate an ID.

    n    nick        Display name changes
    r    role        Role additions or removals
    e    edit        Message edits
    d    delete      Message deletions
    c    channel     Channel-specific message edits/deletions
    v    voice       Voice channel joins, changes and leaves
    m    mute        Mutes
    p    punish      Punishments
    b    ban         Bans

For example, to block logging of display name changes on a user with the ID `125101574820200448`, you would use `!feed serverlog -n125101574820200448`. Multiple options may be chained on the same line.

## !mod

Adds a user to the list of moderators for the server. These users will enjoy elevated privileges with the bot, most notably the ability to ban.

    !mod add <user>
    !mod remove <user>
    !mod list

* `<user>` This can be the person's username with or without discriminator, a mention or their ID.

The server owner does not need to be on this list to use the moderator commands.

## !prune

Removes a certain amount of messages from the channel.

`!prune <amount>`

* `<amount>` The amount of messages to remove. This must be a value between 2 and 100. The message with the command is also included in the messages deleted (ie. 2 will delete the `!prune 2` message and the message just above it).

## !set

Sets a variable for the server.

`!set <option> <value>`

There are 5 options that may be set:

* `mute_role` The role to use with the `!mute` and `!unmute` commands.
* `punish_role` The role to use with the `!punish` and `!unpunish` commands.
* `serverlog_channel` The channel to use for logging display name changes, role changes, message edits/deletions and voice channel changes.
* `absence_channel` The channel to use for `!applyforabsence`.
* `modlog_channel` The channel to use for logging mutes, punishments, kicks and bans.

For example:

`!set serverlog_channel #serverlog`