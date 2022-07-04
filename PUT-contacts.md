`PUT /contacts/:id`

This endpoint will update the specified contact with new information.

## Query parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| id | number | ID of the contact to update |

## JSON body parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| firstName | string | First name or names |
| lastName | string | Last name |
| dateOfBirth | string | Birth date in YYYY-MM-DD format |
| addressNumber | string | Street number of the address |
| streetAddress | string | Street name |
| city | string | City name |
| state | string | State abbreviation, e.g. TX |
| zip | string | Zip code |
| precinct | string | Voting precinct as defined by the city |
| subdivision | string | Name of the subdivision the address is located within |
| email | string | Preferred e-mail address |
| phone | string | Preferred phone number |
| job | string | Occupation |
| notes | string | Notes on the contact |
| tags | array of strings | An array of tags which are used to filter and group this contact |
| votingRecord | array of strings | An array of tags used to record voting history |
| voterId | string | The voter ID of the contact |

Example:

```json
{
  "firstName": "John H.",
  "lastName": "Smith",
  "dateOfBirth": "2001-01-30",
  "addressNumber": "100",
  "streetAddress": "Tree Ln",
  "city": "Houston",
  "state": "TX",
  "zip": "77345",
  "precinct": "52",
  "subdivision": "Creek Hollow",
  "email": "john.smith@example.com",
  "phone": "713-503-1223",
  "job": "Electrician",
  "notes": "Call twice to reach by phone.",
  "tags": [ "republican", "council member", "supervoter" ],
  "votingRecord": [ "2016 primary", "2020 primary", "2020 general" ],
  "voterId": "1234567",
}
```

## JSON Response 

```json
{
  "message": "Contact successfully updated.",
  "contact": {
    "id": 1,
    "firstName": "John H.",
    "lastName": "Smith",
    "dateOfBirth": "2001-01-30",
    "addressNumber": "100",
    "streetAddress": "Tree Ln",
    "city": "Houston",
    "state": "TX",
    "zip": "77345",
    "precinct": "52",
    "subdivision": "Creek Hollow",
    "email": "john.smith@example.com",
    "phone": "713-503-1223",
    "job": "Electrician",
    "notes": "Call twice to reach by phone.",
    "tags": [ "republican", "council member", "super voter" ],
    "votingRecord": [ "2016 primary", "2020 primary", "2020 general" ],
    "voterId": "1234567",
    "createdOn": 1656897760738,
    "lastUpdatedOn": 1656897790245,
  }
}
```