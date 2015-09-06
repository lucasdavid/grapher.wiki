This page describes the development setup process for this project.

* Have [python-3.4](https://www.python.org/) and [neo4j](http://neo4j.com/) installed. If you don't intent to modify the persistence layer and/or are not using the `GraphRepository` persistence layer, you can skip neo4j installation.

* Clone Grapher repository
```shell
$ git clone https://github.com/lucasdavid/grapher
```

* Install the project
```shell
$ cd path/to/grapher
$ python setup.py develop
$ pip install -r tests/requirements-dev.txt
```

* Try to run the tests
```shell
$ nosetests
```
