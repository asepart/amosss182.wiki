# Create or edit user

**URL** : `/users`

**Method** : `POST`

**Auth required** : YES (Admin, User)

**Data example**

```json
{
  "firstName": "Default",
  "lastName": "User",
  "password": "123password",
  "phoneNumber": "+4917123456",
  "loginName": "user"
}
```

When editing an existing user, the password field can be omitted. Admins can edit all users, Users can only edit themselves.

## Success Response
### `204 NO CONTENT`

## Error Response
### `400 BAD REQUEST`
Password for new user is missing.
### `401 UNAUTHORIZED`
Authorization fails.
### `403 FORBIDDEN`
The permissions are not sufficient.
### `404 NOT FOUND`
The given user does not exist.
### `409 CONFLICT`
Admin with same name exists.