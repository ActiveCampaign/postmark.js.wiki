For these API requests you will need to use a account API token. 
Once you obtain it, you will need to use account API client.

``` javascript
let postmark = require("postmark")
const accountToken = "xxxx-xxxxx-xxxx-xxxxx-xxxxxx"
let client = new postmark.AccountClient(accountToken);
```

## Request data removal

``` javascript
client.requestDataRemoval({
 RequestedFor: "john@example.com",
 RequestedBy: "michael@example.com",
 NotifyWhenCompleted: true}).then( result => {
  console.log(result.ID);
  console.log(result.Status);
});

``` 

## Retrieve data removal details

``` javascript
client.getDataRemovalStatus(1).then(result => {
 console.log(result.ID);
 console.log(result.Status);
});
``` 