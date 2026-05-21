# bot1-finalizado
#meu primeiro bot esta finalizado
import discord
import requests
from discord import app_commands
from discord.ext import commands

intents = discord.Intents.default()
intents.message_content = True

bot = commands.Bot(command_prefix='$', intents=intents)
def animall():    
    url = 'https://some-random-api.com/animal/dog'

    res = requests.get(url)
    data = res.json()
    return data['image']


@bot.command('animal')
async def animal(ctx):
     
    image_url = animall()
    await ctx.send(image_url)
@bot.event
async def on_ready():
    print(f'Estamos logados como {bot.user}')
@bot.command()


async def hello(ctx):
    await ctx.send(f'Olá! eu sou um bot {bot.user}!')
@bot.command()
async def of(ctx,of_count='vou ficar of por um tempo'):                                     
    await ctx.send (of_count)           
@bot.command()
async def on(ctx,on_count='voltei pessoal'):                                     
    await ctx.send(on_count)
@bot.command()
async def ola_bot(ctx):
    await ctx.send('ola o que precisa?') 
@bot.command()
async def nada(ctx):
    await ctx.send('então tá, qual que  coisa  é só me chamar')
@bot.command()
async def heh(ctx, count_heh = 5):      
    await ctx.send("he" * count_heh)
@bot.command()
async def g(ctx,count_ganhei = 'anhei'):
    await ctx.send('g' + count_ganhei)
@bot.command()
async def mem(ctx):
    with open('imagens/meme.png', 'rb') as f:
        picture = discord.File(f)
    await ctx.send(file=picture)
@bot.command()
async def mem2(ctx):
    with open('imagens/meme2.png', 'rb') as f:
        picture = discord.File(f)
    await ctx.send(file=picture)
@bot.command()
async def lixo(ctx):
    await ctx.send('para começar a reciclagem devemos reduzir,reciclar e reutilizar tambem devemos colocar o lixo no lugar correto,lixeira azul:papel e papelâo,vermelho:plastico,verde:vidro,amarelo:metal,marrom:lixo orgânico ,preto:madeira,branco: lixo de hospital,roxo lixo radioativo e ciunza: não reciclavel')
@bot.command()
async def p_lixo(ctx):
    await ctx.send('Compre com cuidado!O lixo pode demorar até 300 anos para se decompor coimo por exemplo a borracha')
bot.run("")
