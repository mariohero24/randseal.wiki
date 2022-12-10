#### Coroutine
Returns a `discord.File()` of a seal
## Usage

```py
fun = bot.create_group("fun")
@fun.command()
async def seal(ctx):
  await ctx.respond(file=await client.asyncFile())
```
## Ouputs
<img width="188" alt="image" src="https://user-images.githubusercontent.com/105892653/206870914-04b0a1a3-6eb1-4f9f-9233-0d0f99260db0.png">