# Read User

**URL** : `/users/:name`

**Method** : `GET`

**Auth required** : YES (Admin, User)

## Success Response
### `200 OK`

**Content example**

```json
{
  "firstName": "Default",
  "lastName": "User",
  "phoneNumber": "+4917123456",
  "loginName": "user"
}
```

## Error Response
### `401 UNAUTHORIZED`
Authorization fails.
### `403 FORBIDDEN`
The permissions are not sufficient.
### `404 NOT FOUND`
The given user does not exist.