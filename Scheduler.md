# Scheduler

The Scheduler allows you to schedule tasks to run at a specific time or after a delay, persisting them in the database to survive bot restarts.

## 1. Creating a Scheduler

Use the `octapus.py` CLI to generate a new scheduler class.

```bash
python3 octapus.py make:scheduler Giveaways
```

This will create a file at `application/schedulers/giveaways.py`.

## 2. Setting up Database

Since schedulers often need to store state (like a giveaway ID), you usually need a Model and a Migration.

```bash
# Create migration and model
python3 octapus.py make:migration giveaways
python3 octapus.py make:model Giveaways
```

In your migration file (e.g., `database/migrations/timestamp_giveaways.py`), define the table structure.

## 3. Implementation Example

Here is how to use the generated scheduler in a command.

### The Scheduler Class

The generated `GiveawaysScheduler` inherits from `BaseScheduler`.

```python
# application/schedulers/giveaways.py
from provider.bases.BaseScheduler import BaseScheduler
from provider.utils.SchedulerUtils import *
# ... imports

class GiveawaysScheduler(BaseScheduler):
    def __init__(self, scheduler, bot):
        super().__init__(
            scheduler=scheduler,
            table="giveaways",  # Your table name
            name="giveaways"    
        )
        self.bot = bot

    async def register(self, id, seconds):
        date = datetime.now() + timedelta(seconds=seconds)
        SchedulerUtils.open(id, date) 
        
        self.scheduler.add_job(self.run, 'date', run_date=date, args=[id])

    async def run(self, id):
        SchedulerUtils.close(self, id)
        
        # specific logic (e.g., end the giveaway)
        print(f"Giveaway {id} ended!")
```

### Registering a Task

In your Cog (e.g., `application/cogs/giveaways.py`):

```python
import discord
from discord import app_commands
from discord.ext import commands
from apscheduler.schedulers.asyncio import AsyncIOScheduler

from database.models.giveaways import Giveaways as GiveawaysModel
from application.schedulers.giveaways import GiveawaysScheduler

class GiveawaysCog(commands.Cog):
    def __init__(self, bot):
        self.bot = bot

    @app_commands.command(name="giveaway", description="Start a giveaway")
    async def giveaway(self, interaction: discord.Interaction):
        # 1. Start the asyncio scheduler if not already running (dependent on your setup)
        scheduler = AsyncIOScheduler()
        scheduler.start()
        
        # 2. Add entry to database
        giveaway_id = GiveawaysModel().add(title='New Giveaway')
        
        # 3. Register the schedule (e.g., run in 60 seconds)
        await GiveawaysScheduler(scheduler, self.bot).register(giveaway_id, 60)
        
        await interaction.response.send_message('Giveaway started!')
```
