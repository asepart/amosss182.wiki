# Read project

**URL** : `/projects/:key`

**Method** : `GET`

**Auth required** : YES (Admin)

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

## Error Response
### `401 UNAUTHORIZED`
Authorization fails.
### `403 FORBIDDEN`
The permissions are not sufficient.
### `404 NOT FOUND`
The project does not exist.