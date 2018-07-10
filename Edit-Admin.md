# Create or edit Admin 

**URL** : `/admins`

**Method** : `POST`

**Auth required** : YES

**Data example**

```json
{
  "firstName": "Default",
  "lastName": "Admin",
  "password": "123password",
  "loginName": "admin"
}
```

When editing an existing admin, the password field can be omitted. Admins can only edit themselves.

## Success Response
### `204 NO CONTENT`

## Error Response
### `400 BAD REQUEST`
Password for new admin is missing.
### `401 UNAUTHORIZED`
Authorization fails.
### `403 FORBIDDEN`
The permissions are not sufficient.
### `404 NOT FOUND`
The given admin does not exist.
### `409 CONFLICT`
Admin with same name exists.