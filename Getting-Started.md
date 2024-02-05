Getting started with [Postmark](https://postmarkapp.com/) is very easy. 

In order to start using full potential of this library and [Postmark API](https://postmarkapp.com/developer/api/overview#authentication) which library is using, you will need to:

* [Signup for a new account](https://account.postmarkapp.com/sign_up)
* Retrieve a **Server API token**, from one of the servers you created in your account
* Retrieve an **Account API token** (optional)
* Create a [sender signature](https://account.postmarkapp.com/signatures/new)

Account API token is needed only for admins, for managing account details like domains, signatures, etc.

To read more about tokens, check out our [developer docs](https://postmarkapp.com/developer/api/overview#authentication).

### Documentation

In order to get to know how to use the library and Postmark, we recommend checking out following documentation:

* [Postmark API reference](https://postmarkapp.com/developer/api/overview) - to get to know Postmark API, how all the endpoints work
* [Postmark JS library documentation (this wiki)](https://github.com/ActiveCampaign/postmark.js/wiki) - to get to know this client library which is built upon Postmark API
* [Postmark JS library codebase documentation](https://activecampaign.github.io/postmark.js/) - to get to know the library codebase better



### Sending your first email

Sending email with [Postmark](https://postmarkapp.com/) is super easy, check out the following code example.

The example shows code in Javascript ES5:

``` javascript
var postmark = require("postmark");
var serverToken = "xxxx-xxxxx-xxxx-xxxxx-xxxxxx";
var client = new postmark.ServerClient(serverToken);

client.sendEmail(
    {
        From: "igor@activecampaign.com",
        To: "igor@activecampaign.com",
        Subject: "Hello from Postmark!",
        HtmlBody: "Hello message body."
    }
, function(err, data) {
        console.log(err)
        console.log(data) });
```

Same example using Javascript ES6 code:

``` javascript
import * as postmark from "postmark";
const serverToken = "xxxx-xxxxx-xxxx-xxxxx-xxxxxx";
let client = new postmark.ServerClient(serverToken);

client.sendEmail(
    {
        From: "igor@example.com",
        To: "chris@example.com",
        Subject: "Hello from Postmark!",
        HtmlBody: "Hello message body."
    }
).then(response => {
    console.log("Sending message");
    console.log(response.To);
    console.log(response.Message);
});
```


Please note that in the code example above you need to change <server token> to a server token from your account, and you need to change <sender signature> to a verified signature (from address), you created in your account.

To use the full potential of the library, we recommend using Typescript. Detailed documentation of each library method with additional details about types when using typescript can be found [here](https://ActiveCampaign.github.io/postmark.js/). 

To check out more examples about sending with library, check out [email sending](https://github.com/ActiveCampaign/postmark.js/wiki/Email-sending) section. It should help you going quickly with library usage.