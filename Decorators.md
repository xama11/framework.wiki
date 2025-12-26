# Decorators (Checks)

Decorators (or Checks) allow you to restrict commands based on custom conditions, such as user permissions or roles.

## 1. Creating a Decorator

Use the CLI to generate a new decorator.

```bash
python3 octapus.py make:decorator IsAdmin
```

This will create `application/decorators/isadmin.py`.

## 2. Implementation

The generated file allows you to define the logic for the check.

```python
# application/decorators/isadmin.py
from discord import app_commands

def IsAdmin():
    async def wrap(interaction):
        # Your custom logic here
        if not interaction.user.guild_permissions.administrator: 
            raise IsAdminError()
        return True
    return app_commands.check(wrap)

class IsAdminError(app_commands.errors.CheckFailure):
    def __init__(self):
        super().__init__(":x: You do not have permission to use this command.")
```

## 3. Usage

Import the decorator in your Cog and apply it to a command.

```python
from application.decorators.isadmin import IsAdmin
# ... imports

class MyCog(commands.Cog):
    # ... 

    @app_commands.command(name="secret")
    @IsAdmin()
    async def secret(self, interaction: discord.Interaction):
        await interaction.response.send_message("Secret content!")
```

## 4. Handling Errors

You can handle the custom error in your bot's error handler (e.g., in `application/cogs/events.py`).
