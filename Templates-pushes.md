For these API requests you will need to use a account API token. 
Once you obtain it, you will need to use account API client.

``` javascript
let postmark = require("postmark")
const accountToken = "xxxx-xxxxx-xxxx-xxxxx-xxxxxx"
let accountClient = new postmark.AccountClient(accountToken);
```

## Push templates

``` javascript
client.getTemplates().then(result => {
    console.log(result);
    console.log(result.Templates[0].Name);
    console.log(result.Templates[0].TemplateId);
    console.log(result.Templates[0].Active);
});
```

