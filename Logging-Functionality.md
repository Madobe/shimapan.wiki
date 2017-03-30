Logging by Shimapan is done to a channel which ***must*** be named `#server-log`. The ability to set this via command is being considered.

Upon loading up the bot, it will proceed to traverse each server it is in and store the user details for each member of each server into the MySQL database.

Current log events:

* A user joins the server
* A user leaves the server
* A user changes display names or has a role added/removed
* A user is banned
* A user is unbanned
* A message is edited
* A message is deleted

Other events will be added later.