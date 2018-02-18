# REST requests

In the web platform,in order to introduce the user credentials to obtain its data, you may send a POST request to [http://localhost:8080/user](http://localhost:8080/user). 

## Sending the requests
The data in this request should come as:
 - JSON:
 
```json
{"login":"yourLogin", "password":"yourPassword", "kind":"agentKind"}
```
***
- XML:

```xml
<data>
 <login>yourLogin</login>
 <password>yourPassword</password>
 <agent>agentKind</kind>
</data>
```