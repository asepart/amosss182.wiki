# Submit observation

**URL** : `/tickets/:id/observations`

**Method** : `POST`

**Auth required** : YES (Admin, User)

**Data example**

```json
{
    "outcome": "positive",
    "quantity": "42"
}
```

## Success Response
### `204 NO CONTENT`

## Error Response
### `401 UNAUTHORIZED`
Authorization fails.
### `403 FORBIDDEN`
The permissions are not sufficient.
### `404 NOT FOUND`
Ticket does not exist.