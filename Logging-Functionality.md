# Server Logs

Server logs are written to a channel specified by `!set serverlog_channel <channel>`.

Upon loading up the bot, it will proceed to traverse each server it is in and store the user details for each member of each server into the MySQL database.

Current log events:

* A user joins the server
* A user leaves the server
* A user changes usernames
* A user changes display names
* A user has a role added
* A user has a role removed
* A user is banned
* A user is unbanned
* A message is edited
* A message is deleted
* A user joins a voice channel
* A user changes voice channels
* A user leaves a voice channel

# Moderation Log

Moderation logs are written to a channel specified by `!set modlog_channel <channel>`.

Current log events:

* Mutes
* Punishments
* Kicks
* Bans

Moderation log events are non-specific. If they're on for one person, they're on for everybody. Vice versa.