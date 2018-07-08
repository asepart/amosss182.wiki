# Create or edit ticket

**URL** : `/tickets`

**Method** : `POST`

**Auth required** : YES (Admin)

**Data example**

```json
{
    "id": "1",
    "name": "Developers are hungry",
    "summary": "There is an insufficient amount of pizza available.",
    "description": "A developer is a tool which converts pizza into code.",
    "category": "behavior",
    "status": "open",
    "requiredObservations": "8",
    "projectKey": "pizza"
}
```
Omit id attribute to create a new ticket.

## Success Response
### `204 NO CONTENT`

## Error Response
### `400 BAD CONTENT`
If ticket json is malformed.
### `401 UNAUTHORIZED`
Authorization fails.
### `403 FORBIDDEN`
The permissions are not sufficient.
### `404 NOT FOUND`
When trying to edit an non-existing ticket.