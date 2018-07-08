# Read Admin 

**URL** : `/admins/:name`

**Method** : `GET`

**Auth required** : YES

## Success Response
### `200 OK`

**Content example**

```json
{
  "firstName": "Default",
  "lastName": "Admin",
  "loginName": "admin"
}
```
Admins can only read their own projects.

## Error Response
### `401 UNAUTHORIZED`
Authorization fails.
### `403 FORBIDDEN`
The permissions are not sufficient.
### `404 NOT FOUND`
The given admin does not exist.