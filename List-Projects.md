# List projects

**URL** : `/projects`

**Method** : `GET`

**Auth required** : YES (Admin, User)

## Success Response
### `200 OK`

**Content example**

```json
[{
    "entryKey": "pizza",
    "name": "Pizza Project",
    "owner": "admin
}]
```
When calling as an Admin, all the projects the admin owns are returned. When calling as an User, all projects the user has joined are returned.

## Error Response
### `401 UNAUTHORIZED`
Authorization fails.
### `403 FORBIDDEN`
The permissions are not sufficient.