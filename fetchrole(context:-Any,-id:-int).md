# Coroutine
Returns a `discord.Role` from ID, regardless of the state of your bot's internal cache.
## Parameters
`context`: Can be any object with the `.guild` variable in it. 
`id`: The ID of the role you want to get
## Context Examples
* `discord.Message` (if message is in a guild)
* `discord.Member`
* `discord.ApplicationContext`
* `discord.ext.commands.Context`
* `discord.Guild.owner`.