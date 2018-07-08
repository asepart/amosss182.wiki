# Upload file

**URL** : `/files/:ticket`

**Method** : `POST`

**Auth required** : YES (Admin, User)

The file must be provided as multipart/form-data.

## Success Response
### `200 OK`

**Content example**

`42`

This file id can be used to attach files to tickets or chat messages.

## Error Response
### `400 BAD CONTENT`
Request is malformed.
### `401 UNAUTHORIZED`
Authorization fails.
### `403 FORBIDDEN`
The permissions are not sufficient.
### `404 NOT FOUND`
The ticket does not exist.
### `501 NOT IMPLEMENTED`
The backend has no file storage configured.