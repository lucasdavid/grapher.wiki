This page covers how clients can manipulate resources that extend `EntityResources`.

## Creating
After defining your RESTful resources, your back-end is ready to accept interaction from front-end applications.
For instance, you can create a new Department (given you have the Department `EntityResource`) by sending a [POST request](https://en.wikipedia.org/wiki/POST_(HTTP)) to `departments` end-point.
```shell
curl -X POST http://localhost/departments --data='{"name":"Computer Science"}'
```

Another example: if you have a client python app, with the [requests](http://www.python-requests.org/en/latest/) 
library:
```py
import requests

data = {'name': 'Computer Science'}
response = requests.post('http://localhost/departments', json=data)

assert response.status_code == 200
data = response.json()
department = data['created'][0]

print('Department #%i: %s' % (department['_id'], department['name']))

# I also accept lists for fast insertions!
data = [{'name': 'Department %i' % i} for i in range(10)]
response = requests.post('http://localhost/departments', json=data)

assert response.status_code == 200
departments = response.json()['created']

for department in departments:
    # List the ID of each department created.
    print(department['_id'])

```

## Updating
You can use the **PATCH** and **PUT** methods to update your resources.

```py
import requests

# Requests all departments (return a list with, at most, two elements).
response = requests.get('http://localhost/departments?limit=2')
departments = response.json()['content']

names = ['Psychology', 'Computer Science']

for i, department in enumerate(departments):
    # Update each department's name.
    department['name'] = names[i]

# Requests patch over departments.
response = requests.put('http://localhost/departments', json=departments)
assert response.status_code == 200

```

## Deleting

You can delete selected entries:
```py
response = requests.delete('http://locahost/deparments?query={"_id":5}')
```

Or lists of ids:

```py
import requests

# Requests all departments (return a list with, at most, two elements).
response = requests.get('http://localhost/departments?limit=1')
departments = response.json()['content']

ids = [d['_id'] for d in departments]

# Deletes the first Department retrieved.
response = requests.delete('http://localhost/departments', json=ids)

```
