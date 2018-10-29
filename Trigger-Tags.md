For these API requests you will need to use a server API token. 
Once you obtain it, you will need to use server API client.

``` javascropt
const serverToken = "xxxx-xxxxx-xxxx-xxxxx-xxxxxx"
let postmark = require("postmark")
let client = new postmark.ServerClient(serverToken);
```

## Create tag triggers

``` javascript
client.createTagTrigger({TrackOpens: true, MatchName: "igor4"}).then(result => {
    console.log(result.MatchName);
    console.log(result.TrackOpens);
    console.log(result.ID);
});
``` 

## Retrieve tag trigger

``` javascript
client.getTagTrigger(2345212).then(result => {
    console.log(result.MatchName);
});
``` 

## Update tag trigger

``` javascript
client.editTagTrigger(123456, {MatchName:"password_update"}).then(result => {
    console.log(result.MatchName);
});

``` 

## Delete tag trigger

``` javascript
client.deleteTagTrigger(2345212).then(result => {
   console.log(result.Message);
   console.log(result.ErrorCode);
});

``` 

## Retrieve tag triggers

``` java
client.getTagTriggers().then(result => {
    console.log(result.TotalCount);
    console.log(result.Tags[0].TrackOpens);
    console.log(result.Tags[0].MatchName);
    console.log(result.Tags[0].ID);
});
``` 