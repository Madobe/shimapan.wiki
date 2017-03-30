Shimapan has the four following commands to manage custom commands:

* `!addcom <trigger> <output>`
* `!delcom <trigger>`
* `!editcom <trigger> <output>`
* `!listcom`

The input variables are as such:
* `<trigger>` The keyword that will be used to call the command. For example, to make `!flip`, you would do `!addcom flip <output>`.
* `<output>` What the command will output when called.

Each of them requires the `MANAGE_MESSAGES` permission to be used.

Custom commands are saved into a YAML file at `lib/data/custom_commands.yaml`. This may change to MySQL in the future.

The current format for the YAML file looks like this:

```
server_id:
  trigger: output
  trigger: output
server_id:
  trigger: output
```

...such that the resulting hash from parsing it allows calling with `hash[server_id][trigger]`.