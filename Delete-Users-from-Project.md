# Delete Users from Project

**URL** : `/projects/:key/users/:name`

**Method** : `DELETE`

**Auth required** : YES (Admin)

## Success Response
### `204 NO CONTENT`

## Error Response
### `401 UNAUTHORIZED`
Authorization fails.
### `403 FORBIDDEN`
The permissions are not sufficient.
### `404 NOT FOUND`
The project does not exist.