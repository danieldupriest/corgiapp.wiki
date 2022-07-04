`GET /contacts`

This endpoint retrieves all contacts.

## Query parameters

None

## JSON body parameters

None

## JSON Response 

```json
{
  "contacts": [
    {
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
    },
    {
      "id": 2,
      "firstName": "Jill R.",
      "lastName": "White",
      "dateOfBirth": "1954-02-27",
      "addressNumber": "123",
      "streetAddress": "Apple St",
      "city": "College Station",
      "state": "TX",
      "zip": "77840",
      "precinct": "13",
      "subdivision": "Sandy Brook",
      "email": "jill.white@example.com",
      "phone": "712-123-1445",
      "job": "Housewife",
      "notes": "Watch out for guard dog.",
      "tags": [ "independent", "retired", "volunteer" ],
      "votingRecord": [ "2016 primary", "2016 general", "2020 primary", "2020 general" ],
      "voterId": "5432164",
      "createdOn": 1656896666666,
      "lastUpdatedOn": 1656898894265,
    }
  ]
}
```