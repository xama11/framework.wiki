## Install
```md
python3 cli.py --model User
```

Model é uma forma de utilizar o banco de dados de uma forma simples, você não mexe com SQL diretamente, apenas usa a classe e seus métodos.

## Código base
```python
# database/models/user.py
from provider.bases.BaseModel import BaseModel

class UserModel(BaseModel):
    def __init__(self, table='user'):
        super().__init__(table)
```

## Métodos
### UserModel().find(id=1)
### UserModel().add(param=value)
### UserModel().filter(param=value).first()
### UserModel().filter(param=value).all()
### UserModel().delete(param=value)
### UserModel().edit(where={'id': 1}, param='new_value')