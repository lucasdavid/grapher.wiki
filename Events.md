This page demonstrates how to define events triggered by resources. Events can be a clean option if you want to make small changes in the behavior of your `EntityResources` or `RelationshipResources` without overriding everything altogether.

## Registering events
Every `Resource` has a `EventManager`. They store event labels and handlers associated with each label. To set an event, simply call `.event_manager.register(event, handler)` in your resource initialize step.

```py
from datetime import datetime
from grapher import resources
from [...] import Archives

class Task(resources.EntityResource):
    schema = {'title': {'type': str}, 'lead': {'type': str}}

    @classmethod
    def initialize(cls):
        # Don't forget this!
        if not self.initialized:
            super().initialize()
        
            cls.event_manager.register('before_create', cls.timestamps_creation)
            cls.event_manager.register('after_delete', cls.archive_when_deleted)
	
    @staticmethod
    def timestamps_creation(entries):
        """I'll be executed before an entity's creation!
        """
        for entry in entries:
            entry['created_at'] = datetime.now()
	
    @staticmethod
    def archive_when_deleted(entries):
        deleted_entities = kwargs.pop('entities')
        Archives.archive('me', body=deleted_entities)

```

You can stack handlers on a single event tag:
```py
cls.event_manager \
    .register('before_create', cls.verify_has_permissions) \
    .register('before_create', cls.timestamps_creation)
```

> All stacked handlers are called **in the same order** they were registered.

## Triggering events
You can trigger a event calling `.event_manager.trigger(event)`:

```py
class Group(resources.EntityResource):
    schema = {
        'name': {'type': 'string', 'required': True},
    }

    @classmethod
    def initialize(cls):
        if not cls.initialized:
            super().initialize()
            cls.event_manager().register('get_called', count_resource_retrieve)

    def get(self):
        self.event_manager().trigger('get_called', request_data=request.get_json())
        return super().post()

    @staticmethod
    def count_resource_retrieve(request_data):
        count += 1

```

> This is a toy example. You don't really have to define the `get_called` event, as `get` method already trigger the `before_retrieve` event.
