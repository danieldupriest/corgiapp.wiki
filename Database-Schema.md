This is an overview of the tables in the CORGI back end database and their various fields and meanings. It should be kept in sync with the [CORGI API v1.0](corgi-api-v1.0).

## Tables

### Contacts

| field | type | description |
| ----- | ---- | ----------- |
| id | integer | primary key |
| firstName | text | First name or names |
| lastName | text | Last name |
| dateOfBirth | text | Birth date in YYYY-MM-DD format |
| addressNumber | text | Street number of the address |
| streetAddress | text | Street name |
| city | text | City name |
| state | text | State abbreviation, e.g. TX |
| zip | text | Zip code |
| precinct | text | Voting precinct as defined by the city |
| subdivision | text | Name of the subdivision the address is located within |
| email | text | Preferred e-mail address |
| phone | text | Preferred phone number |
| job | text | Occupation |
| notes | text | Notes on the contact |
| tags | text | JSON containing a list of tags |
| votingRecord | text | JSON containing a list of voting records |
| voterId | text | The voter ID of the contact |
| createdOn | integer | UNIX datestamp of the time the contact was created |
| lastUpdatedOn | integer | UNIX datestamp of the time the contact was last updated |

### Imports

| field | type | description |
| ----- | ---- | ----------- |
| id | integer | primary key |
| filename | text | name of the CSV file |
| config | text | JSON containing the user-provided import configuration |
| conflicts | text | JSON containing a list of the CSV file row numbers of any detected contact conflicts |
| state | text | One of the three following states: "configuring", "resolving", "complete" |