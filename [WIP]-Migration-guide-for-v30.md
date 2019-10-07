Version 30 of Stripe.net contains a number of changes. This guide will help you update your Stripe integration so that it keeps working as expected after you upgrade to v30.

#### Table of Contents  
- [Breaking changes](#breaking-changes)  
   - [Removals](#removals)
   - [Type changes](#type-changes)
   - [Name changes](#name-changes)
   - [Method signature changes](#method-signature-changes)

## Breaking changes

### Removals

The following obsolete properties and methods were removed:

| Removed property/method | Replacement |
|---|---|
| `Customer.AccountBalance` | `Customer.Balance` |
| `Customer.TaxInfo` | `Customer.TaxIds` |
| `Customer.TaxInfoVerification` | `Customer.TaxIds` |
| `Invoice.Billing` | `Invoice.CollectionMethod` |
| `PaymentIntent.AllowedSourceTypes` | `PaymentIntent.PaymentMethodTypes` |
| `Subscription.Billing` | `Subscription.CollectionMethod` |
| `Subscription.Start` | `Subscription.StartDate` |
| `SubscriptionSchedule.Billing` | `SubscriptionSchedule.CollectionMethod` |
| `ChargeCreateOptions.ApplicationFee ` | `ChargeCreateOptions.ApplicationFeeAmount` |
| `CustomerCreateOptions.AccountBalance` | `CustomerCreateOptions.Balance` |
| `CustomerCreateOptions.TaxInfo` | `CustomerCreateOptions.TaxIdData` |
| `CustomerUpdateOptions.AccountBalance` | `CustomerUpdateOptions.Balance` |
| `CustomerUpdateOptions.TaxInfo` | `CustomerUpdateOptions.TaxIdData` |
| `InvoiceCreateOptions.Billing` | `InvoiceCreateOptions.CollectionMethod` |
| `InvoiceListOptions.Billing` | `InvoiceListOptions.CollectionMethod` |
| `InvoiceListOptions.Date` | `InvoiceListOptions.Created` |
| `PaymentIntentCreateOptions.AllowedSourceTypes` | `PaymentIntentCreateOptions.PaymentMethodTypes` |
| `PaymentIntentCreateOptions.OnBehalfOf` | None (this parameter was never supported by the API) |
| `SubscriptionScheduleCreateOptions.Billing` | `SubscriptionScheduleCreateOptions.CollectionMethod` |
| `SubscriptionScheduleUpdateOptions.Billing` | `SubscriptionScheduleUpdateOptions.CollectionMethod` |
| `SubscriptionCreateOptions.Billing` | `SubscriptionCreateOptions.CollectionMethod` |
| `SubscriptionListOptions.Billing` | `SubscriptionListOptions.CollectionMethod` |
| `SubscriptionUpdateOptions.Billing` | `SubscriptionUpdateOptions.CollectionMethod` |
| `Terminal.ConnectionTokenCreateOptions.OperatorAccount` | None (the API no longer supports this parameter) |
| `Terminal.LocationCreateOptions.OperatorAccount` | None (the API no longer supports this parameter) |
| `Terminal.LocationListOptions.OperatorAccount` | None (the API no longer supports this parameter) |
| `Terminal.LocationUpdateOptions.OperatorAccount` | None (the API no longer supports this parameter) |
| `Terminal.ReaderCreateOptions.OperatorAccount` | None (the API no longer supports this parameter) |
| `Terminal.ReaderListOptions.OperatorAccount` | None (the API no longer supports this parameter) |
| `Terminal.ReaderUpdateOptions.OperatorAccount` | None (the API no longer supports this parameter) |


### Type changes

| Property | Old type | New type |
|---|---|---|
| `SetupIntentPaymentMethodOptionsOptions.Card` | `PaymentIntentPaymentMethodOptionsCardOptions` | `SetupIntentPaymentMethodOptionsCardOptions` |

TODO

### Method signature changes

TODO

### Name changes

TODO
