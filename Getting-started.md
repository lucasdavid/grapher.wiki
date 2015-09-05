This page covers introductory topics on grapher: philosophy, ideas and basic concepts.

## Resources

REST leans on simplicity: the idea that web pages, apps and services can be implemented using one - or many - API that exposes [resources](http://restful-api-design.readthedocs.org/en/latest/resources.html). Grapher expects you to define your resources and make them available at a `resources.py` file.

(1) Example of resource:

```py
from grapher import resources

class Home(resources.Resource):
    def get():
        return ['Hello world']

```

Grapher will load all resources available and automatically bind them to an HTTP end-point. In (1), the resource `Home` will be associated to the [/home](http://localhost/home) end-point.

Of course, you can change this by overriding the property `name` or the property `end_point` of your resource.

(2) Overriding `name`:
```py
class Home(resources.Resource):
    name = 'index'
```

(3) Overriding `ent_point`:
```py
class Home(resources.Resource):
    end_point = '/'
```

The code in (2) makes the resource `Home` accessible through the [/index](http://localhost/index) end-point, whereas (3) make it accessible through [/](http://localhost/).

Note: these resources ARE, in fact, Flask-RESTFul resources, which implies that all that it's done with those can be applied here.

