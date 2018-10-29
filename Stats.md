You can retrieve many different statistics by API. Here are couple of examples on how statistics retrieval can be used.

For these API requests you will need to use a server API token. 
Once you obtain it, you will need to use server API client.

``` javascript
const serverToken = "xxxx-xxxxx-xxxx-xxxxx-xxxxxx"
let postmark = require("postmark")
let client = new postmark.ServerClient(serverToken);
```

## Retrieve outbound statistics

``` javascript
client.getOutboundOverview().then(result => {
    console.log(result.Sent);
    console.log(result.BounceRate);
});
```

## Retrieve sent email statistics

``` javascript
client.getSentCounts().then(result => {
   console.log(result.Days[0].Sent);
   console.log(result.Days[0].Date);
});
```

## Retrieve bounced email statistics

``` javascript
client.getBounceCounts().then(result => {
    console.log(result.HardBounce);
    console.log(result.Days);
    console.log(result.Days[0].HardBounce);
});
```

## Retrieve spam email statistics

``` javascript
client.getSpamComplaintsCounts().then(result => {
    console.log(result);
});

```

## Retrieve clicked email statistics

``` javascript
client.getTrackedEmailCounts().then(result => {
    console.log(result.Days[0].Date);
    console.log(result.Days[0].Tracked);
    console.log(result.Tracked);
});
```

## Retrieve opened email statistics

``` javascript
client.getEmailOpenCounts().then(result => {
    console.log(result.Days[0].Opens);
    console.log(result.Days[0].Unique);
    console.log(result.Days[0].Date);
    console.log(result.Opens);
});
```

## Retrieve opened platforms email statistics

``` javascript
client.getEmailPlatformUsage().then(result => {
    console.log(result.Days[0].Unknown);
});
```

## Retrieve email open clients statistics

``` javascript
client.getEmailClientUsage().then(result => {
    console.log(result.Days[0].Date);
    console.log(result.Days[0].Gmail);
    console.log(result.Gmail);
});
```

## Retrieve email open read time statistics

``` javascript
client.getEmailReadTimes().then(result => {
    console.log(result.Days[0].Date);
    console.log(result.Days[0]);
});
```

## Retrieve email click detailed statistics

``` javascript
client.getClickCounts().then(result => {
    console.log(result.Clicks);
    console.log(result.Days[0].Unique);
});
```

## Retrieve email click browser usage statistics

``` javascript
client.getClickBrowserUsage().then(result => {
    console.log(result.Days[0].Chrome);
    console.log(result.Chrome);
});
```

## Retrieve email click platform statistics

``` javascript
client.getClickPlatformUsage().then(result => {
    console.log(result.Days[0].Unknown);
    console.log(result.Unknown);
});
```

Retrieve email click location statistics.

``` javascript
client.getClickLocation().then(result => {
    console.log(result.Days[0].HTML);
    console.log(result.Text);
});
```