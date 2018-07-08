# REST API Documentation

## Authentication
The REST-API uses Http-Basic-Auth.
* [Check Credentials](Check-Credentials) : `GET /login`
## Account-management 
### User
* [List users](List-Users) : `GET /users`
* [Read user](Read-User) : `GET /users/:name`
* [Create or edit user](Edit-User) : `POST /users`
* [Delete user](Delete-User) : `DELETE /users/:name`
### Admin
* [List admin](List-Admins) : `GET /admins`
* [Read admin](Read-Admin) : `GET /admins/:name`
* [Create or edit admin](Edit-Admin) : `POST /admins`
* [Delete admin](Delete-Admin) : `DELETE /admins/:name`
## Projects
* [List projects](List-Projects) : `GET /projects`
* [Read project](Read-Project) : `GET /projects/:name`
* [Create or edit project](Edit-Project) : `POST /projects`
* [Delete project](Delete-Project) : `DELETE /projects/:key`
* [List users of project](List-Users-of-Project) : `GET /projects/:key/users`
* [Delete users form project](Delete-Users-from-Project) : `DELETE /projects/:key/users/:name`
* [Join project](Join-Project) : `POST /join`
* [Get name of project](Get-Name-of-Project) : `GET /join?key=:key`
* [Leave project](Leave-Project) : `POST /leave`
* [List tickets of projects](List-Tickets-of-Project): `GET /projects/:key/tickets`
## Tickets
* [Read ticket](Read-Ticket) : `GET /tickets/:id`
* [Create or edit ticket](Edit-Ticket) : `POST /tickets`
* [Delete ticket](Delete-Ticket) : `DELETE /tickets/:id`
* [Accept ticket](Accept-Ticket) : `POST /tickets/:id/accept`
* [Get observations](Get-Observations) : `GET /tickets/:id/observations`
* [Submit observations](Submit-Observations) : `POST /tickets/:id/observations`
### Ticket-Attachment
* [List ticket-attachment](List-Ticket-Attachments) : `GET /tickets/:id/attachments/`
* [Add ticket-attachment](Edit-Ticket-Attachment) : `POST /tickets/:id/attachments/`
* [Delete ticket-attachment](Delete-Ticket-Attachment) : `DELETE /tickets/:id/attachments/:name`
## Messages
* [Get messages](Get-Messages) : `GET /messages/:ticket?limit=:limit`
* [Wait for new message](Wait-for-new-Message) : `/listen/:ticket?since=:since`
* [Send a message](Send-Message) : `POST /messages/:ticket?attachment=:attachment`
## Files
* [Read file](Read-File) : `GET /files/:id`
* [Create file](Edit-File) : `POST /files/:ticket`
* [Delete file](Delete-File) : `DELETE /files/:id`