This page demonstrates how to define events triggered by resources. Events can be a clean option if you want to make small changes on your `SchematicResources` sub-classes behavior without overriding everything altogether.

To set an event, simply define a method with the name `('before_'|'after_').('create'|'update'|'delete')` in your resource. It will be automatically called during the request handling.

```py
from datetime import datetime
from grapher import resources
from [...] import Archives

class Task(resources.EntityResource):
    schema = {'title': {'type': str}, 'lead': {'type': str}}
	
    def before_create(self, entries):
        """I'll be executed before an entity's creation!
        """
        for entry in entries:
            entry['created_at'] = datetime.now()
	
    def after_delete(self, entries):
        """All deleted entities are copied to an archive, such as files, mails or other databases.
        """
        deleted_entities = kwargs.pop('entities')
        Archives.archive('me', body=deleted_entities)

```

A valid event listener is any combination `(prefix + '_' + suffix)` from bellow:

```antlr
event :- prefix '_' suffix
prefix :- 'before' | 'after'
suffix :- 'retrieve' | 'create' | 'update' | 'delete'
```
