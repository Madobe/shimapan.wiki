Commands on this page are available for all users.

* [!applyforabsence](#applyforabsence)
* [!help](#help)
* [!invite](#invite)
* [!names](#names)
* [!serverinfo](#serverinfo)
* [!userinfo](#userinfo)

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

## !names

Returns the past 20 usernames and nicknames for the specified user.

`!names <user>`

* `<user>` This can be the person's username with or without discriminator, a mention or their ID.

## !serverinfo

Returns basic information about the server this command is called on.

## !userinfo

Returns some basic information about the user specified. Account creation dates are guesstimates made by reversing Discord's algorithm and may be off by a bit. No guarantees on how long it'll work either (they could swap it tomorrow even). Join dates and orders are inaccurate for anybody that was in the server when the bot joined. Anybody after that should be accurate.

`!userinfo <user>`

* `<user>` This can be the person's username with or without discriminator, a mention or their ID.