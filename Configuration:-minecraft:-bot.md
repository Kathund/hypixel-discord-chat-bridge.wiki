# prefix
The prefix option determines the command prefix used for minecraft commands.

## Default Value
`!`

# messageFormat
The messageFormat option is a format for the chat message on the minecraft side, this can be customized to whatever you want, some of the popular formats are:
- `{username} » {message}`
    - Default
- `{username} > {message}`
- `{username}: {message}`

The possible options are:
- `{username}`
    - The user's username who sent the message
- `{message}`
    - The message it self

## Default Value
`{username} » {message}`

# messageRepeatBypassLength

The messageRepeatBypassLength option is a number value that determines the length of a string that will be sent after message in case
`You cannot say the same message twice!` occurs.

## Default Value
`24`