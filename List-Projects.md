# List projects

**URL** : `/projects`

**Method** : `GET`

**Auth required** : YES (Admin, User)

## Success Response
### `200 OK`

**Content example**

```json
{
    "entryKey": "pizza",
    "name": "Pizza Project",
    "owner": "admin
}
```

## Error Response
### `401 UNAUTHORIZED`
Authorization fails.
### `403 FORBIDDEN`
The permissions are not sufficient.