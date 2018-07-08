# Join Project

**URL** : `/join`

**Method** : `POST`

**Auth required** : YES (User)

**Data example**

`pizza`

Supply the project entry key as an ASCII string in the msessage body.

## Success Response
### `204 NO CONTENT`

## Error Response

## Error Response
### `401 UNAUTHORIZED`
Authorization fails.
### `403 FORBIDDEN`
The permissions are not sufficient.
### `404 NOT FOUND`
The project does not exist.
