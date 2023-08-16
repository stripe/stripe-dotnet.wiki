# Changes in 41.0.0 - 2023-08-16

## New API Version
In v41.0.0, `stripe-dotnet` is now pinned to Stripe API version `2023-08-16`. When upgrading, please read the [API upgrade guide](https://stripe.com/docs/upgrades#2023-08-16) and review each item to determine if changes are necessary for your integration to become compatible with `2023-08-16`.

Of particular note: Stripe has *changed the defaults* that apply when you use a PaymentIntent or SetupIntent without specifying the `payment_method_types` parameter. [Read more about this change here](https://stripe.com/docs/upgrades/manage-payment-methods), and carefully review any of your code that calls PaymentIntent or SetupIntent APIs to see if you are affected.

"⚠️" symbol highlights breaking changes.

## ⚠️ Removed
* ⚠️ Remove deprecated constants from `Event`.

## ⚠️ Changed
*⚠️ Generate more accurate types for `AccountSettingsPayoutsScheduleOptions.DelayDays`, `SubscriptionSchedulePhaseOptions.EndDate`, `SubscriptionSchedulePhaseOptions.StartDate`, and
`SubscriptionSchedulePhaseOptions.TrialEnd`. These fields are dates or numbers that also support special signifier strings like "now". They have been changed to use `AnyOf<...>`. ([#2744](https://github.com/stripe/stripe-dotnet/pull/2744))
* ⚠️ Change type of `AccountSettingsPayoutsScheduleOptions.MonthlyAnchor` from string to long. ([#2746](http://github.com/stripe/stripe-dotnet/pull/2746))
* ⚠️ Make `Discount.Start` non-nullable ([#2751](https://github.com/stripe/stripe-dotnet/pull/2751))
* ⚠️ Reflect that `Discount.Subscription` is not expandable ([#2751](https://github.com/stripe/stripe-dotnet/pull/2751))
* ⚠️ Reflect that several fields on `InvoiceLineItem` are expandable. ([#2751](https://github.com/stripe/stripe-dotnet/pull/2751))
