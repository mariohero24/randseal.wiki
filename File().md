# Function
Returns a `discord.File()` of a seal (however, it is not recommended as it is [blocking](https://docs.pycord.dev/en/stable/faq.html#what-does-blocking-mean))
## Usage

```py
fun = bot.create_group("fun")
@fun.command()
async def seal2(ctx):
  await ctx.respond(file=client.File())
```
## Ouputs
<img width="188" alt="image" src="https://user-images.githubusercontent.com/105892653/206870914-04b0a1a3-6eb1-4f9f-9233-0d0f99260db0.png">