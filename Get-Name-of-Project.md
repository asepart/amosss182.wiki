# Get name of project

**URL** : `/join?key=:key`

**Method** : `GET`

**Auth required** : YES (User)

## Success Response
### `200 OK`
**Content example**
`Pizza Project`

## Error Response
### `401 UNAUTHORIZED`
Authorization fails.
### `403 FORBIDDEN`
The permissions are not sufficient.
### `404 NOT FOUND`
The project does not exist.