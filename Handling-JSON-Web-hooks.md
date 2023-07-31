## Handling JSON web hooks with supported types

If you have setup [one or more web hook URLs](https://postmarkapp.com/developer/api/webhooks-api#create-a-webhook) you will probably retrieve the web hooks with http client of your preference. You can use Typescript types from Postmark NodeJS library on JSON web hooks you retrieve.

You can find an example below how to do that, in case you are using [axion](https://github.com/axios/axios) http client.

``` javascript
const httpClient = require('axios');
httpClient.get("https://activeqa:testac2withhooks1@hooks.pm.qashinobi.com/hook/testingjs").then((res:any) => {
 let subscriptionChangeWebhook:postmark.Models.SubscriptionChangeWebhook = res.data[5];
 console.log(subscriptionChangeWebhook.ChangedAt)

 let inboundWebhook:postmark.Models.InboundWebhook = res.data[0];
 console.log(inboundWebhook.From)

 let deliveryWebhook:postmark.Models.DeliveryWebhook = res.data[0];
 console.log(deliveryWebhook.MessageId);

 let spamWebhook:postmark.Models.BounceWebhook = res.data[1];
 console.log(spamWebhook.MessageID);

 let bounceWebhook:postmark.Models.BounceWebhook = res.data[2];
 console.log(bounceWebhook.MessageID)
 console.log(bounceWebhook.ServerID)

 let clickWebhook:postmark.Models.ClickWebhook = res.data[0];
 console.log(clickWebhook.MessageID)

 let openWebhook:postmark.Models.OpenWebhook = res.data[1];
 console.log(openWebhook.MessageID)

}).catch((err:any) => {
 console.log("Error: ", err.message);
});
```