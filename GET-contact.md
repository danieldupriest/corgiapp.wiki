`GET /contacts/:id`

This endpoint retrieves the specified contact.

## Query parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| id | number | ID of the contact to retrieve |

## JSON body parameters

None

## JSON Response 

```json
{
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