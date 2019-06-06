Version 27 of Stripe.net contains a large number of changes. This guide will help you update your Stripe integration so that it keeps working as expected after you upgrade to v27.

#### Table of Contents  
- [Breaking changes](#breaking-changes)  
   - [Changes to `StripeConfiguration`](#changes-to-stripeconfiguration)
   - [Polymorphic parameters](#polymorphic-parameters)
   - [Removals](#removals)
   - [Type changes](#type-changes)
   - [Name changes](#name-changes)
- [Upcoming deprecations](#upcoming-deprecations)
- [New features](#new-features)
    - [Automatic request retries](#automatic-request-retries)
    - [Improved OAuth support](#improved-oauth-support)

## Breaking changes

### Changes to `StripeConfiguration`

The `HttpMessageHandler` and `Timeout` properties on `StripeConfiguration` are gone. In order to use custom message handlers or set other properties, you can now provide your own `System.Net.HttpClient` client instance:
```c#
StripeConfiguration.StripeClient = new StripeClient(
    apiKey,  
    httpClient: new HttpClient(new System.Net.HttpClient(messageHandler)));
```

### Polymorphic parameters

Previously, polymorphic parameters (i.e. request parameters that can be two or more different types) were represented in the library by different properties. For instance, the options class for most list requests had a `Created` property typed as `DateTime` and a `CreatedRange` property typed as `DateRangeOptions`.

In v26, all polymorphic parameters are now represented by a single property that can transparently accept either type (e.g. `Created` on a list options class can now be either a `DateTime` or a `DateRangeOptions`). In addition, some properties that were using boolean flags are now represented by enums.

Here is the list of properties that you'll need to rename in your code:

| Class name | Old property name | New property name |
|---|---|---|
`*ListOptions` | `CreatedRange` | `Created`
`AccountCreateOptions` | `ExternalAccountId` | `ExternalAccount`
`AccountCreateOptions` | `ExternalBankAccount` | `ExternalAccount`
`AccountCreateOptions` | `ExternalCardAccount` | `ExternalAccount`
`AccountUpdateOptions` | `ExternalAccountId` | `ExternalAccount`
`AccountUpdateOptions` | `ExternalBankAccount` | `ExternalAccount`
`AccountUpdateOptions` | `ExternalCardAccount` | `ExternalAccount`
`BalanceTransactionListOptions` | `AvailableOnRange` | `AvailableOn`
`BankAccountCreateOptions` | `SourceBankAccount ` | `Source`
`BankAccountCreateOptions` | `SourceToken` | `Source`
`CardCreateOptions` | `SourceCard` | `Source`
`CardCreateOptions` | `SourceToken` | `Source`
`ChargeCreateOptions` | `SourceCard` | `Source`
`ChargeCreateOptions` | `SourceId` | `Source`
`CustomerCreateOptions` | `SourceCard` | `Source`
`CustomerCreateOptions` | `SourceToken` | `Source`
`CustomerUpdateOptions` | `SourceCard` | `Source`
`CustomerUpdateOptions` | `SourceToken` | `Source`
`ExternalAccountCreateOptions` | `ExternalAccountBankAccount` | `ExternalAccount`
`ExternalAccountCreateOptions` | `ExternalAccountTokenId` | `ExternalAccount`
`InvoiceListOptions` | `DueDateRange` | `DueDate`
`OrderStatusTransitionsOptions` | `CanceledRange` | `Canceled`
`OrderStatusTransitionsOptions` | `FulfilledRange` | `Fulfilled`
`OrderStatusTransitionsOptions` | `PaidRange` | `Paid`
`OrderStatusTransitionsOptions` | `ReturnedRange` | `Returned`
`PayoutListOptions` | `ArrivalDateRange` | `ArrivalDate`
`PlanCreateOptions` | `ProductId` | `Product`
`SourceCreateOptions` | `CardId` | `Card`
`SubscriptionListOptions` | `CurrentPeriodEndRange` | `CurrentPeriodEnd`
`SubscriptionListOptions` | `CurrentPeriodStartRange` | `CurrentPeriodStart`
`SubscriptionScheduleListOptions` | `CanceledAtRange` | `CanceledAt`
`SubscriptionScheduleListOptions` | `CompletedAtRange` | `CompletedAt`
`SubscriptionScheduleListOptions` | `ReleasedAtRange` | `ReleasedAt`
`TaxRateListOptions` | `PercentageRange` | `Percentage`
`TokenCreateOptions` | `BankAccountId` | `BankAccount`
`TokenCreateOptions` | `CardId` | `Card`

Here is the list of special property values that you'll need to update in your code:

| Class name | Old property name and value | New property name and value |
|---|---|---|
`CustomerCreateOptions` | `EndTrialNow = true` | `TrialEnd = SubscriptionTrialEnd.Now`
`PlanTierOptions` | `UpTo = new PlanTierOptions.UpToBound(123)` | `UpTo = 123`
`PlanTierOptions` | `UpTo = new PlanTierOptions.UpToInf()` | `UpTo = PlanTierUpTo.Inf`
`SubscriptionCreateOptions` | `EndTrialNow = true` | `TrialEnd = SubscriptionTrialEnd.Now`
`SubscriptionUpdateOptions` | `EndTrialNow = true` | `TrialEnd = SubscriptionTrialEnd.Now`
`SubscriptionUpdateOptions` | `BillingCycleAnchorNow = true` | `BillingCycleAnchor = SubscriptionBillingCycleAnchor.Now`
`SubscriptionUpdateOptions` | `BillingCycleAnchorUnchanged = true` | `BillingCycleAnchor = SubscriptionBillingCycleAnchor.Unchanged`
`UpcomingInvoiceListLineItemsOptions` | `SubscriptionBillingCycleAnchorNow = true` | `SubscriptionBillingCycleAnchor = SubscriptionBillingCycleAnchor.Now`
`UpcomingInvoiceListLineItemsOptions` | `SubscriptionBillingCycleAnchorUnchanged = true` | `SubscriptionBillingCycleAnchor = SubscriptionBillingCycleAnchor.Unchanged`
`UpcomingInvoiceOptions` | `SubscriptionBillingCycleAnchorNow = true` | `SubscriptionBillingCycleAnchor = SubscriptionBillingCycleAnchor.Now`
`UpcomingInvoiceOptions` | `SubscriptionBillingCycleAnchorUnchanged = true` | `SubscriptionBillingCycleAnchor = SubscriptionBillingCycleAnchor.Unchanged`

### Removals

- The `Mapper` class is gone. In order to deserialize resources, you can use either `Entity.FromJson()` or `Newtonsoft.Json.JsonConvert.DeserializeObject<Entity>()` (where `Entity` is any Stripe entity class, e.g. `Charge` or `PaymentIntent`).

- The properties for the string and expanded versions of expandable fields (e.g. `CustomerId` and `Customer` on `Charge`) no longer have setters.

- The `Invoice` and `InvoiceChargeReason` properties on `PaymentIntentConfirmOptions` are removed.

- The `PaymentIntentLastPaymentError` class is removed.

### Type changes

- `parent` on `order_item` is now expandable. `OrderItem.Parent` is now a `Sku`. The ID is accessible via `OrderItem.ParentId`.

- The `Deauthorize` and `DeauthorizeAsync` methods on `OAuthService` now accept a `OAuthTokenDeauthorizeOptions` instance instead of raw strings for the client ID and account ID.

- `PaymentIntent.LastPaymentError` is now a `StripeError`.

### Name changes

- The `DuplicateChargeDocumentation` property on `DisputeEvidenceOptions` is renamed to `DuplicateChargeDocumentationFileId`.

## Upcoming deprecations

- The following `Set` methods on `StripeConfiguration` are deprecated and have been replaced by properties. Please update your code to use the properties instead, as the methods will be removed in a future major version:

| Method name | Property name |
|---|---|
| `SetApiBase()` | `ApiBase` |
| `SetApiKey()` | `ApiKey` |
| `SetConnectKey()` | `ConnectBase` |
| `SetFilesBase()` | `FilesBase` |

- `RequestOptions.StripeConnectAccountId` is deprecated in favor of `RequestOptions.StripeAccount`.

## New features

### Advanced client usage

The library now supports passing custom HTTP clients. This makes it easier to customize HTTP-related settings, or mock things out in tests. Please refer to the [Advanced client usage](/stripe/stripe-dotnet/wiki/Advanced-client-usage) wiki page for more information.

### Automatic request retries

The library can now automatically retry certain failed requests (on timeouts, or if the API returns an unexpected error). This behavior is disabled by default. You can enable it by creating a `SystemNetHttpClient` instance and setting `maxNetworkRetries` to a non-zero value. We don't recommend setting this higher than `2` or `3`.

See the [Advanced client usage](/stripe/stripe-dotnet/wiki/Advanced-client-usage#enabling-automatic-request-retries) wiki page for an example of how to enable automatic request retries.

### Improved OAuth support

Support for OAuth has been improved. In particular, you can now use the `OAuthTokenService.AuthorizeUrl()` static method to form OAuth redirect URLs.

