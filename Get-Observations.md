# Get observations

**URL** : `/tickets/:id/observations`

**Method** : `GET`

**Auth required** : YES (Admin, User)

## Success Response
**Code** : `200 OK`

**Content example**

```json
[{
    "id": "2",
    "loginName": "demoUser",
    "outcome": "positive",
    "quantity": "42"
}]
```

## Error Response
### `401 UNAUTHORIZED`
Authorization fails.
### `403 FORBIDDEN`
The permissions are not sufficient.
### `404 NOT FOUND`
Ticket does not exist.