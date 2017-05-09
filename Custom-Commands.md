Shimapan uses the `!com` command to manage custom commands.

    !com add <trigger> <output>
    !com remove <trigger> <output>
    !com edit <trigger> <output
    !com list

The input variables are as such:
* `<action>` The action that will be performed. The four values allowed are `add`, `remove`, `edit` and `list`.
* `<trigger>` The keyword that will be used to call the command. For example, to make `!flip`, you would do `!com add flip <output>`.
* `<output>` What the command will output when called.

Adding, removing or editing custom commands requires server owner or moderator privileges, the latter of which is granted via the `!mod` command.

Custom commands now reside in a MySQL database.