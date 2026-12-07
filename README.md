# ai-api-testing

Automated API regression for [Swagger Petstore v3](https://petstore3.swagger.io/).

## Scenario

`collections/petstore-crud.postman_collection.json` runs one pet through its whole life:

| # | Request | Checks |
|---|---|---|
| 1 | `POST /pet` - create | 200, JSON, Pet schema, id / name / status as sent, < 3 s |
| 2 | `GET /pet/{petId}` - read | same pet is stored |
| 3 | `PUT /pet` - update | name and status changed |
| 4 | `GET /pet/{petId}` - read | update is stored |
| 5 | `DELETE /pet/{petId}` - delete | 200, `Pet deleted` |
| 6 | `GET /pet/{petId}` - verify deletion | 404, `Pet not found` |

The pet id is generated per run (`Date.now()`), so runs on the shared sandbox do not collide.

## Run locally

```bash
npm install -g newman
newman run collections/petstore-crud.postman_collection.json
```
