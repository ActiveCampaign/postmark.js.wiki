## Handling JSON web hooks with by using types

If you have setup [one or more web hook URLs](https://postmarkapp.com/developer/api/webhooks-api#create-a-webhook) you will probably retrieve the web hooks with http client of your preference. If you use Typescript, you can use types from Postmark NodeJS library on web hooks you retrieve to manage JSON web hooks easier.

You can find an example below how to do that, in case you are using [axion](https://github.com/axios/axios) http client.

``` javascript
const httpClient = require('axios');

// response from example.com/test is a JSON array
httpClient.get("https://www.example.com/test").then((response:any) => {
  let inboundWebhook:postmark.Models.InboundWebhook = response.data[0];
  console.log(inboundWebhook.From)

  let deliveryWebhook:postmark.Models.DeliveryWebhook = response.data[1];
  console.log(deliveryWebhook.MessageId);

  let bounceWebhook:postmark.Models.BounceWebhook = response.data[2];
  console.log(bounceWebhook.MessageID)
  console.log(bounceWebhook.ServerID)
}).catch((error:Error) => {
  console.log("Error: ", error.message);
});
```