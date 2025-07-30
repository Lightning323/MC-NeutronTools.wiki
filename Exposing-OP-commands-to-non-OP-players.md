You can expose OP commands for non OP players to use in the config.
* command is what you want to expose
* keyword is the keyword non OP players use (`neutron exposed <keyword>`)
* allowArguments is if you want to allow non OP players to pass in additional arguments (`kill <player>` for instance)

in `mp-utils-config.toml`:
```
[[common.expose_op_commands]]
command = "kill @e[type=!player,distance=..10]"
keyword = "asdf"
allow_arguments = false

[[common.expose_op_commands]]
command = "kill"
keyword = "k"
allow_arguments = true
```