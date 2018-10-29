For these API requests you will need to use a server API token. 
Once you obtain it, you will need to use server API client.

``` javascript
let postmark = require("postmark")
const serverToken = "xxxx-xxxxx-xxxx-xxxxx-xxxxxx"
let client = new postmark.ServerClient(serverToken);
```

## Retrieve server

``` javascript
client.getServer().then(result => {
    console.log(result.ApiTokens);
});
``` 

## Update server details

``` javascript
client.editServer({Color:"blues"}).then(result => {
    console.log(result.Color);
});
``` 