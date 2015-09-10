This page covers introductory topics on grapher: philosophy, ideas and basic concepts.

## Resources

Grapher is built over the [RESTful](https://en.wikipedia.org/wiki/Representational_state_transfer) concept. Simply putting, it exposes [resources](http://restful-api-design.readthedocs.org/en/latest/resources.html) through an API which will be consumed by client-side applications (e.g.: web pages, mobile applications, other web services).

(1) Example of resource:

```py
from grapher import resources

class Home(resources.Resource):
    def get():
        return ['Hello world']

```

Grapher will load all resources available and automatically bind them to an HTTP end-point. In (1), the resource `Home` will be associated to the [/home](http://localhost/home) end-point.

> grapher expects you to define your resources and make them available at the `resources.py` file.

Of course, you can change the end-point by overriding the property `name` or the property `end_point` of your resource.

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

> These resources ARE, in fact, Flask-RESTFul resources, which implies that all that it's done with those can be applied here.

For more information on resources, go to the [Basics](https://github.com/lucasdavid/grapher/wiki/Basics) section.