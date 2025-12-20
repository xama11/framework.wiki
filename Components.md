## Buttons
```python
class HelpButtons(discord.ui.View):
    def __init__(self, container):
        super().__init__(timeout=None)
        self.container = container

    @discord.ui.button(label="Button", style=discord.ButtonStyle.gray, custom_id='help-button')
    async def button(self, interaction, button):
        ...
```

Inicialmente, quando um botão é criado ele já é persistente (funciona para sempre, mesmo se o seu bot reiniciar). Caso, queira deixar o botão sendo temporário, coloque `TMP` como prefixo, ficará assim, `TMPHelpButtons`. Com o botão não sendo persistente, você pode colocar mais parâmetros na classe principal.

### No-Persistente Button
```python
class TMPHelpButtons(discord.ui.View):
    def __init__(self, container, customParam): # Nota: Agora você pode criar quantos parâmetros for preciso.
        super().__init__(timeout=None)
        self.container = container

    @discord.ui.button(label="Button", style=discord.ButtonStyle.gray, custom_id='help-button')
    async def button(self, interaction, button):
        ...
```

## Modals
```python
class HelpModal(discord.ui.Modal, title="Help Modal"):
    def __init__(self, container):
        super().__init__(timeout=None)
        self.container = container

    input = discord.ui.TextInput(
        label="Your Input",
        placeholder="Type something...",
        required=True
    )

    async def on_submit(self, interaction: discord.Interaction):
        ...
```

## Selectors

```python
class HelpSeletor(discord.ui.View):
    def __init__(self, container):
        super().__init__(timeout=None)
        self.add_item(self.seletor())
        self.container = container

    def seletor(self):
        select = discord.ui.Select(
            custom_id='help-seletor',
            placeholder="placeholder",
            options = [
                discord.SelectOption(
                    label="Option 1"),
            ]
        )

        select.callback = self.select_callback
        return select

    async def select_callback(self, interaction:discord.Interaction):
        await interaction.response.send_message(interaction.data['values'][0], ephemeral=True)
```

### No-Persistente Selector
```python
class TMPHelpSeletor(discord.ui.View):
    def __init__(self, container, customParam): # Nota: Agora você pode criar quantos parâmetros for preciso.
        super().__init__(timeout=None)
        self.add_item(self.seletor())
        self.container = container

    def seletor(self):
        select = discord.ui.Select(
            custom_id='help-seletor',
            placeholder="placeholder",
            options = [
                discord.SelectOption(
                    label="Option 1"),
            ]
        )

        select.callback = self.select_callback
        return select

    async def select_callback(self, interaction:discord.Interaction):
        await interaction.response.send_message(interaction.data['values'][0], ephemeral=True)
```

Inicialmente, quando um botão é criado ele já é persistente (funciona para sempre, mesmo se o seu bot reiniciar). Caso, queira deixar o botão sendo temporário, coloque `TMP` como prefixo, ficará assim, `TMPHelpSeletor`. Com o botão não sendo persistente, você pode colocar mais parâmetros na classe principal.