# Download file

**URL** : `/files/:id?thumbnail=true|false`

**Method** : `GET`

**Auth required** : NO

Set thumbnail=true to get a thumbnail of the file.

## Success Response
### `307 TEMPORARY REDIRECT`

The `Location`-header in the response indicates where the file can be found.

## Error Response
### `400 BAD CONTENT`
Thumbnail was requested, but file does not support thumbnails.
### `401 UNAUTHORIZED`
Authorization fails.
### `403 FORBIDDEN`
The permissions are not sufficient.
### `404 NOT FOUND`
File does not exist.
### `501 NOT IMPLEMENTED`
The backend has no file storage configured.