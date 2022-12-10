# Function
Returns a `discord.Embed` with a seal image, blank colour, and an optional title

You can edit the embed the same way you could with a normal embed
## Usage
```py
fun = bot.create_group("fun")
@fun.command()
async def seal(ctx):
  await ctx.send(embed=client.Embed())
```
## Ouputs
<img width="195" alt="image" src="https://user-images.githubusercontent.com/105892653/206873525-749df69c-478e-4560-bdf4-d76bde1b0280.png">