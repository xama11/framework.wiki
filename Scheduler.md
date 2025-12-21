## Prepare
```md
# Criando o scheduler
python3 cli.py --scheduler giveaways

# Agora, vamos criar a forma que vamos registrar, irei usar um comando
python3 cli.py --ccc giveaways

# No banco de dados, precisamos criar um model e um migrations
python3 cli.py --model giveaways

```


### Configurando
```python
# application/cogs/giveaways.py
@app_commands.command(name="giveaways", description="Giveaways description")
    async def giveaways(self, interaction):
        scheduler = AsyncIOScheduler()
        scheduler.start()
        
        giveawayId = GiveawaysModel().add(title='title here')
        
        await GiveawaysScheduler(scheduler, self.bot).register(giveawayId, 3)
        
        await interaction.response.send_message('giveaway added')
```

```python
# database.migrations.giveaways.py
class Giveaways:
    def table(self):
        return '''
            CREATE TABLE IF NOT EXISTS giveaways (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                title VARCHAR(45) NOT NULL
            );
            '''
    
    def seeders(self):
        return [] # INSERT INTO giveaways () VALUES ()
```
