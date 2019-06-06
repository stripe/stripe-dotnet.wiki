This page illustrates some advanced usages of `StripeClient` and `SystemNetHttpClient`.

**Note:** this documentation applies to Stripe.net v27.0.0 or more recent.

### Using a proxy server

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

E.g. to use Xamarin's [`AndroidClientHandler`](https://docs.microsoft.com/en-us/xamarin/android/app-fundamentals/http-stack?tabs=macos#androidclienthandler):

```c#
using System.Net.Http;
using Stripe;

var handler = new Xamarin.Android.Net.AndroidClientHandler();
var httpClient = new HttpClient(handler);

var stripeClient = new StripeClient(
    stripeApiKey,
    httpClient: new SystemNetHttpClient(httpClient)
);
StripeConfiguration.StripeClient = stripeClient;
```

### Using custom base URLs

This is useful to send API requests to a local server, e.g. [stripe-mock](https://github.com/stripe/stripe-mock):

```c#
using Stripe;

var stripeClient = new StripeClient(
    stripeApiKey,
    apiBase: "http://localhost:12111",
    filesBase: "http://localhost:12111",
);
StripeConfiguration.StripeClient = stripeClient;
```

### Enabling automatic request retries

```c#
using Stripe;

var stripeClient = new StripeClient(
    stripeApiKey,
    httpClient: new SystemNetHttpClient(maxNetworkRetries: 2)
);
StripeConfiguration.StripeClient = stripeClient;
```