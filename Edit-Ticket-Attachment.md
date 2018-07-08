# Add Ticket Attachment

**URL** : `/tickets/:id/attachments`

**Method** : `POST`

**Auth required** : YES (Admin, User)

**Data example**

`42`

Supply the attachment id (received as response from file upload9 as an ASCII string in the message body.

## Success Response
### `204 NO CONTENT`

## Error Response
### `401 UNAUTHORIZED`
Authorization fails.
### `403 FORBIDDEN`
The permissions are not sufficient.
### `404 NOT FOUND`
The ticket does not exist.
