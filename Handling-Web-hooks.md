## Handling easier JSON web hooks with Typescript types

If you have setup [one or more web hook URLs](https://postmarkapp.com/developer/api/webhooks-api#create-a-webhook) you will probably retrieve the web hooks with http client of your preference. If you use Typescript you can use types from Postmark NodeJS library web hooks you retrieve to easier manage JSON web hook objects.

You can find an example below how to do that, in case you are using [axion](https://github.com/axios/axios) http client.

``` javascript
const httpClient = require('axios');

// response from example.com/test is a JSON array
httpClient.get("https://www.example.com/test").then((response:any) => {
  let subscriptionChangeWebhook:postmark.Models.SubscriptionChangeWebhook = response.data[0];
  console.log(subscriptionChangeWebhook.ChangedAt)

  let inboundWebhook:postmark.Models.InboundWebhook = response.data[1];
  console.log(inboundWebhook.From)

  let deliveryWebhook:postmark.Models.DeliveryWebhook = response.data[2];
  console.log(deliveryWebhook.MessageId);

  let spamWebhook:postmark.Models.BounceWebhook = response.data[3];
  console.log(spamWebhook.MessageID);

  let bounceWebhook:postmark.Models.BounceWebhook = response.data[4];
  console.log(bounceWebhook.MessageID)
  console.log(bounceWebhook.ServerID)

  let clickWebhook:postmark.Models.ClickWebhook = response.data[5];
  console.log(clickWebhook.MessageID)

  let openWebhook:postmark.Models.OpenWebhook = response.data[6];
  console.log(openWebhook.MessageID)

}).catch((error:Error) => {
  console.log("Error: ", error.message);
});
```