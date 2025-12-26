The ORM layer is built on top of `pypika` for query building, supporting MySQL and SQLite3.

### Configuration

Configure the connection via environment variables in the `.env` file.

```bash
# .env Example
DB_DRIVE=sqlite3 # or mysql
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=secret
DB_DATABASE=myapp
```

### Creating a Model

Inherit from `BaseModel` and specify the table name.

```python
# Terminal: python3 octapus.py make:model User

# database/models/user.py
from provider.bases.BaseModel import BaseModel

class User(BaseModel):
    def __init__(self):
        super().__init__('users')
```

### Retrieving Data

#### All records

```python
users = User().get().all()
```

#### Find by ID

```python
user = User().find(1)
```

#### Filtering

```python
# Users with name 'John'
johns = User().filter(name='John').all()

# Single user by email
user = User().filter(email='test@example.com').first()
```

#### Sorting and Limits

```python
# Top 10 most recent users
recent = User().get().orderBy('created_at', 'desc').limit(10).all()
```

### Data Persistence

#### Insert (Add)

```python
User().add(
    name='Jane Doe',
    email='jane@example.com'
)
```

#### Update (Edit)

```python
User().edit(
    where={'id': 1},
    name='Jane Smith'
)
```

#### Delete (Delete)

```python
User().delete(id=1)
```
> ⚠️ **Warning**: Always provide filters when deleting.

---

## CLI and Migrations

The framework uses the `octapus.py` script for code and database management.

### Generators (Make)

**Create Model**
```bash
python3 octapus.py make:model ModelName
```
*Generates file in database/models/*

**Create Migration**
```bash
python3 octapus.py make:migration TableName
```
*Generates file in database/migrations/*

### Migrations (Load)

**Run Migrations**
```bash
python3 octapus.py load:migrate fresh
```
*Loads new migrations.*

**Update/Force (Refresh)**
```bash
python3 octapus.py load:migrate refresh
```
> ⚠️ Reloads migrations (may clear existing data).

---

## Internal Architecture

- **BaseModel**: Main interface. Combines query building and execution.
- **SQLQueryBuilder**: Wrapper around pypika to generate SQL.
- **ExecutorsModel**: Executes cursors and fetches results.
- **Database**: Manages database connection.
