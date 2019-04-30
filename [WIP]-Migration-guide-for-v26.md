Version 26 of Stripe.net contains a large number of changes. This guide will help you update your Stripe integration so that it keeps working as expected after you upgrade to v26.

## Breaking changes

### Changes to `StripeConfiguration`

The `HttpMessageHandler` and `Timeout` properties on `StripeConfiguration` are gone. In order to use custom message handlers or set other properties, you can now pass your own HTTP client:
```c#
StripeConfiguration.StripeClient = new StripeClient(new HttpClient(new System.Net.HttpClient(messageHandler)));
```

### Polymorphic parameters

__TODO__

### Removals

- The `Mapper` class is gone. In order to deserialize resources, you can use either `Resource.FromJson()` or `Newtonsoft.Json.JsonConvert.DeserializeObject<Resource>()` (where `Resource` is a Stripe entity class, e.g. `Charge` or `PaymentIntent`).

- The properties for the string and expanded versions of expandable fields (e.g. `CustomerId` and `Customer` on `Charge`) no longer have setters.

- The `Invoice` and `InvoiceChargeReason` on `PaymentIntentConfirmOptions` are removed.

- The `PaymentIntentLastPaymentError` class is removed. 

### Type changes

- `parent` on `order_item` is now expandable. `OrderItem.Parent` is now a `Sku`. The ID is accessible via `OrderItem.ParentId`.

- The `Deauthorize` and `DeauthorizeAsync` methods on `OAuthService` now accept a `OAuthTokenDeauthorizeOptions` instance instead of raw strings for the client ID and account ID.

- `PaymentIntent.LastPaymentError` is now a `StripeError`.

### Name changes

- The `DuplicateChargeDocumentation` property on `DisputeEvidenceOptions` is renamed to `DuplicateChargeDocumentationFileId`.

## Upcoming deprecations

__TODO__

## New features

### Automatic request retries

The library can now automatically retry certain failed requests (on timeouts, or if the API returns an unexpected error). This behavior is disabled by default. You can enable it by setting `StripeConfiguration.MaxNetworkRetries` to a non-zero value. `3` is a reasonable value.

### Telemetry

The library can now report request latencies to Stripe. This will help us improve the API's overall latency. This is disabled by default, to enable it simply set `StripeConfiguration.EnableTelemetry` to `true`.

### Improved OAuth support

__TODO__
