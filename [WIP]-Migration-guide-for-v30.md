Version 30 of Stripe.net contains a number of changes. This guide will help you update your Stripe integration so that it keeps working as expected after you upgrade to v30.

#### Table of Contents  
- [Breaking changes](#breaking-changes)  
   - [Removals](#removals)
   - [Type changes](#type-changes)
   - [Name changes](#name-changes)
   - [Method signature changes](#method-signature-changes)

## Breaking changes

### Removals

The following obsolete properties were removed:

| Removed property/method | Replacement |
|---|---|
| `ChargeCreateOptions.ApplicationFee ` | `ChargeCreateOptions.ApplicationFeeAmount` |
| `Customer.AccountBalance` | `Customer.Balance` |
| `Customer.TaxInfo` | `Customer.TaxIds` |
| `Customer.TaxInfoVerification` | `Customer.TaxIds` |
| `CustomerCreateOptions.AccountBalance` | `CustomerCreateOptions.Balance` |
| `CustomerCreateOptions.TaxInfo` | `CustomerCreateOptions.TaxIdData` |
| `CustomerUpdateOptions.AccountBalance` | `CustomerUpdateOptions.Balance` |
| `CustomerUpdateOptions.TaxInfo` | `CustomerUpdateOptions.TaxIdData` |
| `Invoice.Billing` | `Invoice.CollectionMethod` |
| `InvoiceCreateOptions.Billing` | `InvoiceCreateOptions.CollectionMethod` |
| `InvoiceListOptions.Billing` | `InvoiceListOptions.CollectionMethod` |
| `InvoiceListOptions.Date` | `InvoiceListOptions.Created` |
| `Issuing.Card.Billing` | None (this field was never supported by the API) |
| `PaymentIntent.AllowedSourceTypes` | `PaymentIntent.PaymentMethodTypes` |
| `PaymentIntentCreateOptions.AllowedSourceTypes` | `PaymentIntentCreateOptions.PaymentMethodTypes` |
| `PaymentIntentCreateOptions.OnBehalfOf` | None (this parameter was never supported by the API) |
| `PlanTier.UnitAmountDecinal` | `PlanTier.UnitAmountDecimal` |
| `RequestOptions.StripeConnectAccountId` | `RequestOptions.StripeAccount` |
| `SourceAuBecsDebit.AccountNumber` | None (this field was never supported by the API) |
| `SourceAuBecsDebit.Last3` | None (this field was never supported by the API) |
| `StripeResponse.ResponseJson` | `StripeResponse.Content` |
| `StripeResponse.RequestDate` | `StripeResponse.Date` |
| `Subscription.Billing` | `Subscription.CollectionMethod` |
| `Subscription.Start` | `Subscription.StartDate` |
| `SubscriptionCreateOptions.Billing` | `SubscriptionCreateOptions.CollectionMethod` |
| `SubscriptionListOptions.Billing` | `SubscriptionListOptions.CollectionMethod` |
| `SubscriptionSchedule.Billing` | `SubscriptionSchedule.CollectionMethod` |
| `SubscriptionScheduleCreateOptions.Billing` | `SubscriptionScheduleCreateOptions.CollectionMethod` |
| `SubscriptionScheduleUpdateOptions.Billing` | `SubscriptionScheduleUpdateOptions.CollectionMethod` |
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

Additionally, the following types were formerly declared as C# `enum`s and are now subclasses of a new `StringEnum` class:

- `PlanTierUpTo`
- `SubscriptionBillingCycleAnchor`
- `SubscriptionTrialEnd`

This should have no impact on your integration, as the possible values can still be access with the same syntax (e.g. `SubscriptionTrialEnd.Now`).

### Method signature changes

TODO

### Name changes

TODO
