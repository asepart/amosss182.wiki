# Delete Admin

**URL** : `/admins/:name`

**Method** : `DELETE`

**Auth required** : YES

## Success Response
### `204 NO CONTENT`

## Error Response
### `401 UNAUTHORIZED`
Authorization fails.
### `403 FORBIDDEN`
The permissions are not sufficient.
### `404 NOT FOUND`
The given admin does not exist.