For these API requests you will need to use a account API token. 
Once you obtain it, you will need to use account API client.

``` javascript
let postmark = require("postmark")
const accountToken = "xxxx-xxxxx-xxxx-xxxxx-xxxxxx"
let accountClient = new postmark.AccountClient(accountToken);
```

You can easily list and manage all sender signatures within your account.

## Retrieve sender signatures

``` javascript
accountClient.getSenderSignatures().then(result => {
    console.log(result.TotalCount);
    console.log(result.SenderSignatures);
    console.log(result.SenderSignatures[0].Domain);
});
```

## Retrieve sender signature details

``` javascript
accountClient.getSenderSignature(1234567).then(result => {
    console.log(result);
    console.log(result.Confirmed);
    console.log(result.Domain);
});
```

## Create a new sender signature

``` javascript
accountClient.createSenderSignature({Name: "John Smith", FromEmail: "from@example.com"}).then(result => {
    console.log(result);
});
```

## Update sender signature

``` javascript
accountClient.editSenderSignature(1234567, { Name: "Michael Smith"}).then(result => {
    console.log(result);
});
```

## Delete existing sender signature

``` javascript
accountClient.deleteSenderSignature(1234567).then(result => {
    console.log(result.Message);
});
```