## Handling JSON web hooks with by using types

If you have setup [one or more web hook URLs](https://postmarkapp.com/developer/api/webhooks-api#create-a-webhook) you will probably retrieve the web hooks with http client of your preference. If you use Typescript, you can use types from Postmark NodeJS library on web hooks you retrieve to manage JSON web hooks easier.

You can find examples below how to do that, in case you are using [axion](https://github.com/axios/axios) http client.

``` javascript
const httpClient = require('axios');

httpClient.get("https://www.example.com/inbound-hook").then((response:any) => {
  let inboundWebhook:postmark.Models.InboundWebhook = response.data;
  console.log(inboundWebhook.From)
}).catch((error:Error) => {
  console.log("Error: ", error.message);
});
```

``` javascript
const httpClient = require('axios');

httpClient.get("https://www.example.com/delivery-hook").then((response:any) => {
  let deliveryWebhook:postmark.Models.DeliveryWebhook = response.data;
  console.log(deliveryWebhook.MessageId);
}).catch((error:Error) => {
  console.log("Error: ", error.message);
});
```

``` javascript
const httpClient = require('axios');

httpClient.get("https://www.example.com/bounce-hook").then((response:any) => {
  let bounceWebhook:postmark.Models.BounceWebhook = response.data;
  console.log(bounceWebhook.MessageID)
  console.log(bounceWebhook.ServerID)
}).catch((error:Error) => {
  console.log("Error: ", error.message);
});
```

Webhooks are available in Postmark NodeJS model, since version 3.0.19.