This page illustrates some advanced usages of `StripeClient` and `SystemNetHttpClient`.

### Using a proxy

```c#
using System.Net;
using System.Net.Http;
using Stripe;

var handler = new HttpClientHandler
{
    Proxy = new WebProxy(proxyUrl),
    UseProxy = true,
};
var httpClient = new HttpClient(handler);

var stripeClient = new StripeClient(
    stripeApiKey,
    httpClient: new SystemNetHttpClient(httpClient)
);
StripeConfiguration.StripeClient = stripeClient;
```

### Using a custom message handler

### Using custom base URLs

