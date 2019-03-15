Config.yml:
```
##########################################################
# +————————————————————————————————————————————————————+ #
# |—————————  COMMANDEXECUTOR CONFIGURATION  ——————————| #
# |——————————————————      v1.2      ——————————————————| #
# +————————————————————————————————————————————————————+ #
# |         For any bug/questions/suggestions:         | #
# |               visit the main thread.               | #
# +————————————————————————————————————————————————————+ #
##########################################################
# Permissions list:
#  - commandexecutor.access : give access to the command (by default for everyone)
#  - commandexecutor.reload : give acces to the reload command (by default only for op)


# +————————————————————————————————————+ #
# |————        Configuration       ————| #
# +————————————————————————————————————+ #

# List of commands executed by console when a player enter /ce <command> (or his aliases); without backslash '/'
# Every commands can be renammed by aliases
# %player% = player name
# %sendMessage% = send message to the player (the command must start with %sendMessage%)
# %permission% = need the permission to execute the command
commands: 
  command1:
  - '%permission%mycoolcommand.command1'
  - 'kill %player%'
  - 'say I just killed %player%!'
  command2:
  - 'say %player% said hello!'
  - '%sendMessage%&7You have said hello to everybody!'

# Message for no-permission:
no-perm: '&cYou don''t have permission.'

# Message for unknown command:
unknown-command: '&cUnknown command. Type "/help" for help.'

# Show in console when a player used /commandexecutor
sendConsoleMessage: true
```

**commands** _(List)_: list of list of commands executed in /commandexecutor. e.g: if list contains a 'test' list command, the final command will be /commandexecutor test.
* You can use some variable in commands:
  *  * %player% = player name _(e.g: _Andross)_
  *  * %sendMessage% = send message to the player (the command must start with %sendMessage%) _(e.g: '%sendMessage%&7Hello world!')_
  *  * %permission% = need the permission to execute the command _(e.g: %permission%mycoolcommand.command1)_


**no-perm** _(String)_: simple message send to players when they don't have the permission


**unknown-command** _(String)_: simple message send to players when they don't used well the command


**sendConsoleMessage** _(Boolean)_: if true, the plugin will write in console everytime a player used a command from CommandExecutor

