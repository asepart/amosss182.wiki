# Send Message to Ticket Channel

**URL** : `/messages/:ticket?attachment=:attachment`

**Method** : `POST`

**Auth required** : YES (Admin, User)

**Data example**

`Hello, World!`

## Success Response
### `204 NO CONTENT`

## Error Response
### `400 BAD REQUEST`
Attachment does not belong to ticket.
### `401 UNAUTHORIZED`
Authorization fails.
### `403 FORBIDDEN`
The permissions are not sufficient.
### `404 NOT FOUND`
The ticket does not exist.