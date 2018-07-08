# Accept ticket

**URL** : `/tickets/:id/accept`

**Method** : `POST`

**Auth required** : YES (Admin)

## Success Response
### `204 NO CONTENT`

## Error Response
### `401 UNAUTHORIZED`
Authorization fails.
### `403 FORBIDDEN`
The permissions are not sufficient.
### `404 NOT FOUND`
When trying to edit an non-existing ticket.