This page describes the development setup process for this project.

1. Have [python-3.4](https://www.python.org/) and [neo4j](http://neo4j.com/) installed. If you don't intent to modify the persistence layer and/or are not using the `GraphRepository` persistence layer, you can skip neo4j installation.

2. Clone Grapher repository
```shell
$ git clone https://github.com/lucasdavid/grapher
```

3. Install the project
```shell
$ cd path/to/grapher
$ python setup.py develop
$ pip install -r tests/requirements-dev.txt
```

4. Try to run the tests
```shell
$ nosetests
```
