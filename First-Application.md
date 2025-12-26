# Tutorial: Creating a Fishing Command

This tutorial will guide you step-by-step in creating an interactive "Fish" command (`/fish`) using the Octapus framework. We will use the dependency injection system (Containers) and Components (Buttons) to create a complete experience.

## 1. Generating Files

First, let's use the `octapus.py` CLI to generate the necessary base structure. We will need a Command, a Container (for logic and embeds), and Components (for interaction).

Run the following commands in the terminal:

```bash
# 1. Create the command (Cog)
python3 octapus.py make:command Fishing

# 2. Create the container (Logic and Embeds)
python3 octapus.py make:container Fishing

# 3. Create the components (Buttons/Views)
python3 octapus.py make:components Fishing
```

This will create the following files:
- `application/cogs/fishing.py`
- `application/containers/fishing.py`
- `application/containers/components/fishing.py`

---

## 2. Implementing Logic (Container)

Let's start with the **Container**. It will be responsible for processing the fishing logic (calculating what was caught) and generating the response Embeds.

Edit the file: `application/containers/fishing.py`

```python
import discord
import random

class FishingContainer:
    def __init__(self):
        # Simple list of fish and simulated probabilities
        self.fishes = [
            ("🐟 Sardine", "Common"),
            ("🐠 Clownfish", "Uncommon"),
            ("🐡 Pufferfish", "Rare"),
            ("🦈 Shark", "Legendary"),
            ("👢 Old Boot", "Trash")
        ]

    def catch_fish(self):
        """Simulates catching a random item"""
        return random.choice(self.fishes)

    def embed_start(self, interaction):
        """Initial Embed"""
        embed = discord.Embed(
            title="🎣 Fishing", 
            description="You prepared your fishing rod. Click the button below to cast the line!",
            color=discord.Color.blue()
        )
        embed.set_footer(text=f"Requested by {interaction.user.name}")
        return embed
    
    def embed_result(self, interaction, fish, rarity):
        """Result Embed"""
        color = discord.Color.green() if rarity != "Trash" else discord.Color.red()
        
        embed = discord.Embed(
            title="🎣 Fishing Result", 
            description=f"You pulled the line and caught: **{fish}**\nRarity: *{rarity}*",
            color=color
        )
        return embed
```

---

## 3. Creating Interaction (Components)

Now let's configure the button the user will click. When clicked, it will call the container's logic.

Edit the file: `application/containers/components/fishing.py`

```python
import discord

class FishingButtons(discord.ui.View):
    def __init__(self, container):
        super().__init__(timeout=None)
        self.container = container

    @discord.ui.button(label="Cast Line", emoji="🎣", style=discord.ButtonStyle.primary, custom_id='fish_cast')
    async def cast_button(self, interaction: discord.Interaction, button: discord.ui.Button):
        # Fishing logic
        fish_name, rarity = self.container.catch_fish()
        
        # Generate result embed using the container
        embed = self.container.embed_result(interaction, fish_name, rarity)
        
        # Update original message and remove buttons (view=None) to prevent spam
        await interaction.response.edit_message(embed=embed, view=None)
        
        # Optional: If you want to allow fishing again, you could pass 'self' again in the view
        # await interaction.response.edit_message(embed=embed, view=self)
```

---

## 4. Connecting Everything (Command)

Finally, let's configure the Command to start the process, connecting the Container and Components.

Edit the file: `application/cogs/fishing.py`

```python
from discord.ext import commands
from discord import app_commands

# Imports of our created files
from application.containers.fishing import FishingContainer
from application.containers.components.fishing import FishingButtons
from application.decorators import cooldown

class Fishing(commands.Cog):
    def __init__(self, bot):
        self.bot = bot
        # Instantiate the container
        self.container = FishingContainer()

    @app_commands.command(name="fish", description="Start a fun fishing session!")
    @cooldown.cooldown('fish', seconds=5) # 5 seconds cooldown
    async def fish(self, interaction):
        # Create view passing the container
        view = FishingButtons(self.container)
        
        # Create initial embed
        embed = self.container.embed_start(interaction)
        
        # Send response
        await interaction.response.send_message(embed=embed, view=view)
        
    @fish.error
    async def error(self, interaction, error):
        await interaction.response.send_message(f"Error: {error}", ephemeral=True)
        
async def setup(bot):
    await bot.add_cog(Fishing(bot))
```

## 5. Testing

1. Restart your bot to load the new Cog.
2. In Discord, type `/fish`.
3. You will see the initial Embed with the button.
4. Click "Cast Line" and see your prize!

---

## Structure Summary

- **Command (`cogs/fishing.py`)**: Entry point. Receives the `/fish` command and starts the interaction.
- **Container (`containers/fishing.py`)**: "Brain". Contains business logic (`catch_fish` function) and presentation logic (`Embeds` creation).
- **Components (`components/fishing.py`)**: Interactivity. Manages buttons and calls the container to process actions.
