# List Admins

**URL** : `/admins`

**Method** : `GET`

**Auth required** : YES

## Success Response

**Code** : `200 OK`

**Content example**

```json
[
  {
    "firstName": "Default",
    "lastName": "Admin",
    "loginName": "admin"
  },
  {
    "firstName": "Nobody",
    "lastName": "Admin",
    "loginName": "nobodyadmin"
  }
]
```

## Error Response
### `401 UNAUTHORIZED`
Authorization fails.
### `403 FORBIDDEN`
The permissions are not sufficient.
