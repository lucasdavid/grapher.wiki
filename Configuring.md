In your `settings.py` file, you have access to three distinct configuration classes:
`Development`, `Testing` and `Production`. The one truly effective is the one assigned
to `settings.effective`, at the end of the file. This class will be passed to Flask in
the initialization process and, of course, used by grapher during its whole execution.

In order for grapher to communicate with neo4j, it must know your credentials.
In the `Development` class, set the `database` property.
```py
Dev.DATABASES = {
    'default': {
        'uri': '127.0.0.1:7474/db/data/',
        'username': 'neo4j',
        'password': 'root',
    }
}

```

You can declare a new setting, as long as it extends the `settings.Settings` class.
```py
from grapher import settings
from grapher.settings import Development as Dev, Testing as Tes, Production as Pro

class SuperRestrictiveProduction(Pro):
    ...

settings.effective = SuperRestrictiveProduction

```
