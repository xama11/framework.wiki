`octapus.py` is the framework's command-line interface (CLI) tool, designed to automate common development tasks such as creating boilerplate files and managing database migrations.

## Basic Usage

The general syntax for using the CLI is:

```bash
python3 octapus.py command:area argument
```

- **command**: The action to be performed (e.g., `make`, `load`).
- **area**: The context or file type to be manipulated (e.g., `model`, `migration`, `migrate`).
- **argument**: The name of the artifact or specific parameter (e.g., `User`, `fresh`).

## Available Commands

### 1. Make (Generators)

The `make` command is used to generate files based on pre-defined templates.

#### Structure
```bash
python3 octapus.py make:<type> <Name>
```

#### Available Types

| Type | Description | Output Path |
|------|-----------|------------------|
| `model` | Creates a database model (ORM) | `database/models/name.py` |
| `migration` | Creates a database migration | `database/migrations/timestamp_name.py` |
| `command` | Creates a Cog command (bot/app) | `application/cogs/name.py` |
| `container` | Creates a dependency injection container | `application/containers/name.py` |
| `components` | Creates a component | `application/containers/components/name.py` |
| `decorator` | Creates a decorator | `application/decorators/name.py` |
| `scheduler` | Creates a task scheduler | `application/schedulers/name.py` |

#### Examples

```bash
# Create a model named 'User'
python3 octapus.py make:model User

# Create a migration for the 'users' table
python3 octapus.py make:migration users

# Create a new Cog command named 'General'
python3 octapus.py make:command General
```

---

### 2. Load (Loaders)

The `load` command is used to execute processes, primarily related to the database.

#### Migrations

The `load:migrate` command manages the execution of database migrations.

**Run New Migrations (Fresh)**

Loads migrations that have not yet been executed.

```bash
python3 octapus.py load:migrate fresh
```

**Reload Migrations (Refresh)**

Forces the re-execution of migrations.
> ⚠️ **Warning**: This may overwrite existing tables and data depending on the migration implementation.

```bash
python3 octapus.py load:migrate refresh
```

---

### 2. Load (Database Seeding/Migration)

The `load` command is used to run database migrations.

```bash
python3 octapus.py load:migrate <option>
```

#### Options

- `fresh`: Runs all migrations from scratch (setup).
- `refresh`: Re-runs migrations (force update).

#### Example

```bash
# Setup database
python3 octapus.py load:migrate fresh
```

## Help

To view quick help in the terminal:

```bash
python3 octapus.py --help
```
