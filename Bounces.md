In order to manage bounces, there are many different options within Postmark API client. 
Check out the code examples on how to use the [bounces API](https://postmarkapp.com/developer/api/bounce-api) feature.

For these API requests you will need to use a server API token. 
Once you obtain it, you will need to use server API client.

``` javascript
let postmark = require("postmark")
const serverToken = "xxxx-xxxxx-xxxx-xxxxx-xxxxxx"
let client = new postmark.ServerClient(serverToken);
```

``` javascript
// retrieve delivery stats
client.getDeliveryStatistics().then(result => {
    console.log(result.Bounces[0].Name);
});
``` 
Retrieve all the bounces:

``` javascript
// retrieve a list of bounces
client.getBounces({count:1, offset:0}).then(result => {
    console.log("Get Bounces");
    console.log(result.Bounces[0].RecordType);
    console.log(result.Bounces[0].ID);
    console.log(result.Bounces.length);
});
```

``` javascript


// retrieve a single bounce by bounce ID
Bounce bounce = client.getBounce(bounceId);
System.out.println(bounce.getDescription());
```

``` java
// retrieve a single bounce dump
BounceDump bounceDump = client.getBounceDump(bounceId);
```

``` java
// activate a single bounce message
Bounces bounces = client.getBounces(Parameters.init().build("count", 1).build("offset", 0).build("inactive",true));
client.activateBounce(bounces.getBounces().get(0).getId());
```

``` java
// retrieve a list of all bounce tags
ArrayList<String> bounceTags = client.getBounceTags();
System.out.println(bounceTags);
```