# Function
Returns a `discord.File()` of a seal (however, it is not recommended as it is [blocking](https://docs.pycord.dev/en/stable/faq.html#what-does-blocking-mean))
## Usage
```py
@bot.command()
async def seal(ctx):
  await ctx.respond(file=client.File())
```