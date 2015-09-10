This page covers **grapher** basics, such as resources declaration. If you haven't setup the project yet, take a look at the [installing](https://github.com/lucasdavid/grapher/wiki/Installing) section.

## Defining basic resources

Grapher is built over the [RESTful](https://en.wikipedia.org/wiki/Representational_state_transfer) concept. I.e., it exposes resources through an API which will be consumed by client-side applications (e.g.: web pages, mobile applications, other web services).

In order to define a resource, simply declare a subclass of `Resource` in the `resources.py` file:
```py
class Book(resources.Resource):
    def get(self):
        return self.response('Hello world')

    def post(self):
        raise NotImplementedError

    def patch(self):
        raise NotImplementedError

    def put(self):
        raise NotImplementedError

    def delete(self):
        raise NotImplementedError

```

Done! You don't even have to restart the server. Going to [localhost/book](http://localhost/book) will give you access to the `book` resource. You can, of course, switch the `end-point` of a resource:
```py
class Book(resources.Resource):
    end_point = 'books'
    def get(self):
        return 'Hello world'

```

## Resources for entities
The resource declared above doesn't really do much, except for saying "Hello world". `EntityResource` is an extension of `Resource` for entities that can be persisted in a database.
```py
class Post(resources.EntityResource):
    schema = {
        'title': {'type': 'string'},
        'lead': {'type': 'string'},
        'body': {'type': 'string'},
        'created_at': {'type': 'datetime'},
        'times_seen': {'type': 'integer'},
    }

```

Now [localhost/posts](http://localhost/posts) gives you access to manipulate the resource `Post`. To learn how to do this, see [interacting with resources](https://github.com/lucasdavid/grapher/wiki/Interacting-with-resources).

Schematics are based on the awesome project [cerberus](http://docs.python-cerberus.org/). Naturally, all of their validation rules apply here. Please refer to their documentation when writing your own schematics.

> Notice that end-points associated with `EntityResources` are automatically pluralized. To prevent this behavior, simply set the property `pluralize` in your resource as `False`, or the property `PLURALIZE_ENTITIES_NAMES` in your effective setting class as `False`. The former will prevent any resource from pluralizing its name, unless explicitly stated otherwise.

## Resources for relationships
Two entity resources can maintain a relationship described by a `RelationshipResource`.

```py
class User(resources.EntityResource):
    schema = {'name': {'type': 'string', 'required': True, 'empty': False, 'minlength': 4}}

class Group(resources.EntityResource):
    schema = {'name': {'type': 'string', 'required': True, 'empty': False, 'minlength': 2}}

class Members(resources.RelationshipResource):
    origin = Group
    target = User
    cardinality = Cardinality.many

    schema = {
        'since': {'type': 'string'}
    }

```

The resource `Members` will be available at [localhost/members](http://localhost/members).

## Available properties
The following classes exemplifies all available properties for resources. As `EntityResource` and `RelationshipResource` are sub-classes of `Resource`, all properties in the latter are also available at the former ones.

### Resource
```py
class Home(resources.Resource):
    # Name, used for documentation purposes. 
    # It's also used to entail the resource 
    # end-point, when this one was not provided.
    name = 'Index'

    # Description, used for documentation purposes.
    description = 'Index, the first resource'

    # End-point associated with resource.
    end_point = '/index'
    
    # Methods allowed.
    methods = ('GET', 'HEAD', 'OPTIONS', 'POST', 'PATCH', 'PUT', 'DELETE')

```

### EntityResource
```py
from .core import resources, repositories, serializers

class User(resources.EntityResource):
    # Defines if resource name should be pluralized or not. 
    pluralize = settings.effective.PLURALIZE_ENTITIES_NAMES

    # Repository class used for data persistence.
    # Default repository communicates with Neo4j database.
    repository_class = repositories.EntityRepository

    # Serializer class for input/output of data.
    serializer_class = serializers.DynamicSerializer
    
    # Persistence schema.
    schema = {
        'name': {
            'type': str,
            'required': True,
            'help': 'The unique identity of a user.',
			'identity': True,
        },
        'email': {
            'type': str,
            'required': False,
            'help': 'A valid email account through which the user can be contacted.',
			'index': True,
        },
        'password': {
            'type': str,
            'required': True,
            'help': 'The password used by the user to log in the system.',
			'visible': False,
        }
    }
```

### RelationshipResource

```py
class Founder(resources.RelationshipResource):
    # Origin entity of the relationship. Must be a EntityResource or 
    # a string that represents a EntityResource defined in resources.
    origin = Group

    # Target entity of the relationship. Must be a EntityResource or 
    # a string that represents a EntityResource defined in resources.
    target = User

    # The cardinality of the relationship.
    cardinality = Cardinality.one

    # Persistence schema of the data that's stored with the relationship.
    schema = {
        'at': {'type': 'datetime'}
    }
```
