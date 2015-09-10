This page covers advanced usage of **grapher**.

## Taking control over the code-flow
If you wish to change the default behavior of `EntityResources` or `RelationshipResources`, you can do it by simply overriding your **resource class** correspondent method.
```py
from flask_restful import request
from .core import resources

class Task(resources.EntityResource):
    schema = {
        'title': {'type': str},
        'lead': {'type': str},
    }
	
    def get(self):
        identity = request.args.get('identity')
	
        # Never raise 404. If task doesn't exist, create it.
        task = self.repository.find(identity) or self.repository.create({})
        
        # Serialize data, preventing sensible data to be sent to clients.
        task, fields = self.serializer.project(task)
	
        return self.response(task, projection=fields)

```

## Using other databases

It's perfectly plausible if you don't think Neo4J is the ideal database for your problem. In that case, just create a 
`repositories.py` file in `grapher` and implement the interface `grapher.repositories.Repository`. For example,
let's say you want to use [MongoDB](https://www.mongodb.org/):

```py
from .core import repositories

class MongoRepository(repositories.Repository):
    def all(self, skip=0, limit=None):
        [...]

    def find(self, identity):
        [...]

    def where(self, **query):
        [...]

    def create(self, entities):
        [...]

    def update(self, entities):
        [...]

    def delete(self, entities):
        [...]

```

Finally, just implement a `ModelResource` which refers to this repository:
```py
from .core import resources
from . import repositories

class Department(resources.ModelResource)
    schema = {...}

    repository_class = repositories.MongoRepository

```

The `Department` resource is now handled by `MongoRepository`,
which means its persistence is made by in a MongoDB database.
