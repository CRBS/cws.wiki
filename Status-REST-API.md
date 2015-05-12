[servicestatus]: /CAMERA/cws/wiki/ServiceStatus-Json
| Call | Example URL |
|------|-------------|
|[Status](#status)| /rest/status |

## Status

Returns status of Application

##### Method: `GET`
##### Path: `/rest/status`
##### Content-Type: `application/json`
##### Content: No content needed

##### Return: `Json representation of ServiceStatus` [Example Json][servicestatus] 
##### Error: `Returns 500 Internal Service Error`

Example **CURL** call:
``` bash
curl -X GET -H "Content-Type: application/json" https://localhost:8080/rest/status
```