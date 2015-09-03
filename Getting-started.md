This page covers introductory topics on grapher.

## Setting a database
Although this can be changed easily, grapher uses [neo4j](http://neo4j.com/) - a graph database - as its main persistence back-end. You can download neo4j from [here](http://neo4j.com/download/).

## Creating a new vertex of grapher
[vertex](https://github.com/lucasdavid/vertex) can be used as a shortcut to use grapher, as it already implements the `manage.py`, `resources.py` and `settings.py` files.

Install grapher and vertex and run the server:
```shell
$ cd your/repositories/folder
$ git clone https://github.com/lucasdavid/grapher
$ cd grapher
$ python setup.py install
$ cd ..
$ git clone https://github.com/lucasdavid/vertex
$ cd vertex
$ python manage.py runserver
```

Go to [http://localhost/](http://localhost/) and check if the docs are displayed.

## Configuring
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
