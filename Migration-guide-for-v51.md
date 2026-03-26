# Migration guide for v51

This version of the SDK uses API version `2026-03-25.dahlia`. If the format of this API version looks new to you, see our new [API release process](https://stripe.com/blog/introducing-stripes-new-api-release-process).

Please review our API changelog for `2026-03-25.dahlia` to understand all the breaking changes to the Stripe API, the reasons behind them and potential alternatives.

The Stripe.net SDK specific [changelog for v51](https://github.com/stripe/stripe-dotnet/blob/master/CHANGELOG.md) has the corresponding changes in the SDKs as well as SDK specific breaking changes.

## .NET 5 and 7 are no longer supported

.NET 5 and 7 are no longer supported. The package now requires .NET 6 or .NET 8+.

**Action required**: Upgrade to a supported .NET version before updating to the latest SDK version. For more information, see our [language version support policy](https://docs.stripe.com/sdks/versioning?lang=dotnet#stripe-sdk-language-version-support-policy).

Note that this is the last major release that supports .NET 6. Please make plans to update to at least .NET 8 before September 2026.

## System.Text.Json replaces Newtonsoft.Json as the default serializer

This release switches the default JSON library to System.Text.Json (STJ), adds support for clearing fields via explicit null assignment, and fixes V2 decimal field types. Previously, Stripe.net used Newtonsoft.Json (Json.NET) for all serialization and deserialization. Starting in v51, System.Text.Json (STJ) is the default JSON library for:

- Deserializing API responses
- Serializing request bodies (V2 JSON requests)
- `ToJson()` output on all Stripe objects

Newtonsoft.Json remains in the package for backward compatibility. Stripe objects still carry both `[JsonProperty]` and `[STJS.JsonPropertyName]` attributes, so your own code that serializes Stripe objects using Newtonsoft will continue to work.

### If you don't customize serialization (most users)

No changes needed. The switch is transparent — API calls, response parsing, and webhook event construction all work the same way.

### If you use `StripeConfiguration.SerializerSettings`

This property is now `[Obsolete]`. Replace it with `SerializerOptions`:

**Before:**

```csharp
StripeConfiguration.SerializerSettings = new JsonSerializerSettings
{
    Formatting = Formatting.None
};
```

**After:**

```csharp
StripeConfiguration.SerializerOptions = new JsonSerializerOptions(
    StripeConfiguration.DefaultStjSerializerOptions())
{
    WriteIndented = false
};
```

### If you use `ToJson()`

`ToJson()` now produces STJ output. In most cases the JSON is identical to what would be returned in previous versions, but there are differences to be aware of:

- **Property ordering** may differ (STJ uses declaration order by default; Newtonsoft used alphabetical with some overrides)
- **Decimal fields** now serialize as JSON strings (e.g., `"9.99"` instead of `9.99`) when re-serializing Stripe objects using either STJ or Newtonsoft. This matches the Stripe API's wire format.

If you parse `ToJson()` output or re-serialize Stripe objects and depend on exact formatting, update your expectations.

### If you serialize Stripe objects with your own serializer

Stripe entity classes now carry `[STJS.JsonConverter(typeof(STJStripeEntityConverter))]` and options classes carry `[STJS.JsonConverter(typeof(STJStripeOptionsConverter))]`. This means returning a Stripe object from an ASP.NET controller will serialize correctly out of the box — no custom configuration needed:

```csharp
[HttpGet("/customer/{id}")]
public async Task<Customer> GetCustomer(string id)
{
    return await _customerService.GetAsync(id);
}
// Returns correctly serialized JSON using STJ
```

### STJ attributes on all target frameworks

Previously, STJ attributes were only generated for .NET 6+ targets (behind `#if NET6_0_OR_GREATER`). They are now present on all supported target frameworks, including .NET Standard 2.0 and .NET Framework 4.6.2.

## Clearing fields with explicit null assignment

stripe-dotnet previously had no way to clear a field value through the SDK. Setting an options property to `null` was indistinguishable from never setting it — the field was silently omitted from the request.

Starting in v51, options classes use property set-tracking. When you explicitly assign `null` to a property, the SDK sends:

- `field=` (empty string) in V1 form-encoded requests — this clears the field
- `"field": null` in V2 JSON requests — this sets the field to null

### Clearing a V1 field

**Before (broken — null was silently dropped):**

```csharp
// This did NOT clear pause_collection — it was omitted from the request
await subscriptionService.UpdateAsync(subscriptionId,
    new SubscriptionUpdateOptions
    {
        PauseCollection = null
    });
```

**After (works):**

```csharp
// This now sends pause_collection= to clear the field
await subscriptionService.UpdateAsync(subscriptionId,
    new SubscriptionUpdateOptions
    {
        PauseCollection = null
    });
```

The code is identical — the behavior change is in the SDK. If you previously set properties to `null` expecting them to be omitted, this is a behavior change.

### Clearing a V2 field

```csharp
// Sends {"contact_phone": null} in the JSON body
await accountService.UpdateAsync(accountId,
    new V2.Core.AccountUpdateOptions
    {
        ContactPhone = null
    });
```

### If you relied on null being omitted

If your code sets options properties to `null` and depends on them being excluded from the request, stop setting those properties entirely. Only set properties you intend to send.

**Before (null was silently dropped — worked by accident):**

```csharp
var options = new CustomerUpdateOptions
{
    Name = shouldUpdateName ? newName : null,  // null = omit
};
```

**After (null now sends — intentional clear):**

```csharp
var options = new CustomerUpdateOptions();
if (shouldUpdateName)
{
    options.Name = newName;
}
// Don't set Name at all if you don't want to send it
```

## V2 decimal fields use proper decimal types

V2 API fields with `format: decimal` (such as `percent_ownership` on Account relationships) previously generated as `string`. They now generate as `decimal`, matching the V1 behavior. The SDK ensures these `decimal` values serialize as JSON strings on the wire (e.g., `"75.25"` not `75.25`), which is what the Stripe API expects. For STJ (now the default), this uses `[JsonNumberHandling(WriteAsString)]`; for Newtonsoft, a `DecimalStringConverter` is applied.

**Before:**

```csharp
var options = new V2.Core.AccountCreateOptions
{
    Identity = new V2.Core.AccountCreateIdentityOptions
    {
        Individual = new V2.Core.AccountCreateIdentityIndividualOptions
        {
            Relationship = new V2.Core.AccountCreateIdentityIndividualRelationshipOptions
            {
                PercentOwnership = "75.25"  // was string
            }
        }
    }
};
```

**After:**

```csharp
var options = new V2.Core.AccountCreateOptions
{
    Identity = new V2.Core.AccountCreateIdentityOptions
    {
        Individual = new V2.Core.AccountCreateIdentityIndividualOptions
        {
            Relationship = new V2.Core.AccountCreateIdentityIndividualRelationshipOptions
            {
                PercentOwnership = 75.25m  // now decimal
            }
        }
    }
};
```

### Reading V2 decimal fields

```csharp
// Before
string pct = account.Identity.Individual.Relationship.PercentOwnership;
double parsed = double.Parse(pct);

// After
decimal pct = account.Identity.Individual.Relationship.PercentOwnership;
// Already a decimal — no parsing needed
```

### Affected V2 fields

V1 decimal fields already used `decimal` — only V2 fields are affected:

| Resource | Field |
|----------|-------|
| `V2.Core.Account` | `Identity.Individuals[].Relationship.PercentOwnership` |
| `V2.Core.AccountPerson` | `Relationship.PercentOwnership` |
| Corresponding create, update, and token params for both types | |
