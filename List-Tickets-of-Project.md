# List Tickets of Project

**URL** : `/projects/:key/tickets`

**Method** : `GET`

**Auth required** : YES (Admin, User)

## Success Response
### `200 OK`

**Content example**

```json
[
  {
    "id": "1",
    "name": "Developers are hungry",
    "summary": "There is an insufficient amount of pizza available.",
    "description": "A developer is a tool which converts pizza into code.",
    "category": "behavior",
    "status": "open",
    "requiredObservations": "8",
    "projectKey": "pizza"
  }
]
```

## Error Response
### `401 UNAUTHORIZED`
Authorization fails.
### `403 FORBIDDEN`
The permissions are not sufficient.
### `404 NOT FOUND`
The project does not exist.