## Instalação

```md
# Clone o framework
1. git clone https://github.com/xama11/framework xama11-app

# Copie o arquivo de ambiente
2. cp env.example .env

# Configure as variáveis de ambiente
3. Edite o arquivo .env conforme sua necessidade
```

Pronto! Agora você já pode usufruir do **xama11**.

## Primeiro comando

```md
python3 cli.py --ccc Help
```

Ao executar esse comando no terminal, o ambiente inicial do projeto é preparado automaticamente.
Esse processo cria a estrutura base necessária para o funcionamento do framework.

Serão gerados:

* **Cog**
* **Containers**
* **Components**

### Conceitos

> #### Cog

O **Cog** é o comando base do `discord.py`.
Ele é essencial para qualquer aplicação, pois organiza e registra os comandos do bot de forma modular.

> #### Containers

Os **Containers** são usados para manter uma melhor organização do código.
Neles, normalmente são criados métodos reutilizáveis, como:

* Criação de embeds
* Ações auxiliares
* Funções compartilhadas entre comandos

> #### Components

Os **Components** são responsáveis pelos elementos interativos do Discord, como:

* Modals
* Botões
* Select Menus (Selectors)

É nessa camada que você constrói a interação direta com o usuário.