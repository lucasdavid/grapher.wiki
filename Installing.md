This page will walk you through the installation steps for grapher.

## Setup a database
Although this can be changed easily, grapher uses [neo4j](http://neo4j.com/) - a graph database - as its main persistence back-end. You can download neo4j from [here](http://neo4j.com/download/).

## Creating a new vertex of grapher
You can start using grapher as soon as you install it. It might be a little confusing at the beginning, though. For this reason, a base-project called [vertex](https://github.com/lucasdavid/vertex) was created. It can be used as a shortcut to use grapher, as it already implements the necessary `manage.py`, `resources.py` and `settings.py` files.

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

Go to [http://localhost/](http://localhost/) and check if the docs are displayed. Congratulations! You've successfully installed grapher!

