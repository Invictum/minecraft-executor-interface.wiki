MEI Web channel provides REST api endpoint to accept request for commands execution and schedule.

### Endpoint
Template
`http://host:{port}/rest/{resource}`, e. g. `http://example.org/rest/command`

### Headers
Following headers should be provided:
* `Content-Type: application/json`
* `Auth: {token}`, token from plugin configuration

### Authorization
Authorization provided by populating token value to `Auth` header

### Requests example
**Execute command**
```
POST http://example.org/rest/command
{
   command: "set time 0",
   control: true,
   conditions: [
      "user_online": "player1"
   ]
}
```
Execute `set time 0` when player1 is online, if condition fails command will be scheduled for execution on next poll time. If `control` flag set to false command will be executed only once, even if conditions failed.

Response
```
Status code 201
```

**List commands**
```
GET http://example.org/rest/command
```

Response
```
Status code 200
{
   {command: "set time 0", conditions: ["user_online": "player1"], uuid: "sdg3-sdf5-hjkk-4356"},
}
```
Only commands with conditions and last failed execution attempt returned.

**Remove command**
```
DELETE http://example.org/rest/command/sdg3-sdf5-hjkk-4356
```
Removes command from pool by specified UUID.

Response
```
Status code 200
```