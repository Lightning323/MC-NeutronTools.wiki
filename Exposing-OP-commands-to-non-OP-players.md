You can expose OP commands for non-OP players.
* command is what you want to expose
* keyword is the keyword non OP players use (`neutron command <keyword>`)
* allowArguments is if you want to allow non OP players to pass in additional arguments

in `mp-utils-config.toml`:
```
[[common.expose_op_commands]]
command = "kill @e[type=!player,distance=..10]"
keyword = "asdf"
allow_arguments = false

[[common.expose_op_commands]]
command = "time set"
keyword = "t"
allow_arguments = true
```

Use the `neutron listAddedCommands` command to see added custom commands