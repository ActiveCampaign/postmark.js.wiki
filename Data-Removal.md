For these API requests you will need to use a account API token. 
Once you obtain it, you will need to use account API client.

``` javascript
let postmark = require("postmark")
const accountToken = "xxxx-xxxxx-xxxx-xxxxx-xxxxxx"
let client = new postmark.AccountClient(accountToken);
```

## Request data removal

``` javascript
client.getServer().then(result => {
    console.log(result.ApiTokens);
});
``` 

## Retrieve data removal details

``` javascript
client.editServer({Color:"blues"}).then(result => {
    console.log(result.Color);
});
``` 