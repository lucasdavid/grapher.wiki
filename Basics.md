This page covers **Grapher** basics, such as models creation, projecting and paginating. 
If you haven't setup the project yet, take a look at [vertex](https://github.com/lucasdavid/vertex) repository, a small grapher usage demo.

## Defining basic models

Grapher is built over the concept of [REST](https://en.wikipedia.org/wiki/Representational_state_transfer). 
Each model created is exposed as a API Resource, which will be consumed by client-side applications, 
such as web pages, mobile applications or other web services.

In order to define a model, simply go to the `grapher/resources.py` file and declare a subclass of `GraphModelResource`:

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

Done! You don't even have to restart the server. You can access [http://localhost/post](http://localhost/post), which
is the default end-point to where this resource were mapped.

You can switch the end-point, of course:

```py
from .core import resources

class Department(resources.EntityResource):
    end_point = '/nice-departments'
    schema = {'name': {'type': 'string', 'required': True, 'minlength': 4}}

```

Use [http://localhost/nice-departments](http://localhost/nice-departments) to manipulate the resource.

Note: schematics are based on the awesome project [cerberus](http://docs.python-cerberus.org/).
Naturally, all of their validation rules apply here.
Please refer to their documentation when writing your own schematics.
