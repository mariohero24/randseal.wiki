# Function
Returns a `discord.File()` of a seal (however, it is not recommended as it is blocking)
## Usage
```py
@bot.command()
async def seal(ctx):
  await ctx.respond(file=client.File())
```