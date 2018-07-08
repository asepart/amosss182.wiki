# List User

**URL** : `/users`

**Method** : `GET`

**Auth required** : YES

## Success Response

**Code** : `200 OK`

**Content example**

```json
[
  {
    "firstName": "Default",
    "lastName": "User",
    "phoneNumber": "+4917123456",
    "loginName": "user"
  },
  {
    "firstName": "Nobody",
    "lastName": "User",
    "phoneNumber": "000",
    "loginName": "nobodyuser"
  }
]
```

## Error Response
### `401 UNAUTHORIZED`
Authorization fails.
### `403 FORBIDDEN`
The current account is not an `Admin`-account
