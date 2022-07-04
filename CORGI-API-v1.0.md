This is an overview of API endpoints made available by the CORGI back end server.

## Endpoints

### Contacts

This provides manual methods for creating, editing and deleting contacts within the CORGI application.

| Endpoint | Description |
| -------- | ----------- |
| [DELETE /contacts/:id](DELETE-contacts) | Delete the specified contact |
| [GET /contacts](GET-contacts) | Get a list of all contacts |
| [GET /contacts/:id](GET-contact) | Retrieve the specified contact |
| [POST /contacts](POST-contacts) | Create a new contact |
| [PUT /contacts](PUT-contacts) | Update a contact's information |

### Imports

This allows import of contacts from a CSV file. Importing is a multi-step process, where as many contacts as possible are imported automatically, but some may require manual intervention when conflicts are detected.

| Endpoint | Description |
| -------- | ----------- |
| [DELETE /imports/:id](DELETE-import) | Cancel a partially completed import batch |
| [GET /imports](GET-imports) | Get a list of all imports |
| [GET /imports/:id](GET-import) | Retrieve the specified import state |
| [POST /imports](POST-imports) | Begin a new import procedure by submitting a CSV file |
| [PUT /imports/:id/configure](PUT-imports) | Configure settings for the specified import procedure |
| [PUT /imports/:id/merge](PUT-merge) | Begin merge of newly imported contacts with existing |
| [PUT /imports/:id/resolve/:id](PUT-resolve) | Resolve the specified import conflict |