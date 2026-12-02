# Cirreum.Runtime.Communications 2.0.0 — Azure Communication Services providers removed

## Why this release exists

Microsoft is retiring Azure Communication Services email and SMS on September 30, 2028, and the
services are already closed to new customers. A provider that cannot be newly adopted and has a
fixed end date is not something this package should keep registering, so 2.0.0 removes both Azure
providers. Email is served by SendGrid and SMS by Twilio.

## What's new

### SendGrid and Twilio are the registered providers

`AddEmailServices()` and `AddSmsServices()` keep their signatures. What they register changes:

```csharp
builder.AddEmailServices()   // SendGrid
       .AddSmsServices();    // Twilio
```

The package no longer references `Cirreum.Communications.Email.Azure` or
`Cirreum.Communications.Sms.Azure`, so the Azure Communication Services SDK is no longer pulled
into an application through this package.

### `Email.Azure` and `Sms.Azure` configuration is no longer read

Instances configured under `Cirreum:Communications:Providers:Email.Azure` or
`Cirreum:Communications:Providers:Sms.Azure` are not registered. The sections are ignored rather
than rejected: there is no startup error and no warning. An `IEmailService` or `ISmsService` that
one of those instances supplied stops resolving, so move each instance to `SendGrid` or `Twilio`
before upgrading. Keeping the instance key leaves keyed resolution unchanged:

```json
"SendGrid": {
  "Instances": {
    "default": { "Name": "sendgrid-api-key", "MaxRetries": 3, "SandboxMode": false }
  }
}
```

### `EmailResult.CorrelationId`

`EmailResult.CirreumelationId` is now `EmailResult.CorrelationId`. The old name was a spelling
error; the correction arrives through `Cirreum.Communications.Email` 1.0.114. No provider has set
the property, so only code that reads or assigns it by name is affected.

## Compatibility

- **Breaking for applications with `Email.Azure` or `Sms.Azure` instances.** Follow
  [MIGRATION-v2.md](https://github.com/cirreum/Cirreum.Runtime.Communications/blob/main/docs/MIGRATION-v2.md).
- **Breaking for code that references `EmailResult.CirreumelationId`.** Rename to `CorrelationId`.
- **No change for applications already on SendGrid and Twilio** beyond the package version.
  Configuration, health checks, bulk settings, and default and keyed resolution are unchanged.
- An application that must keep sending through an existing Azure Communication Services resource
  until the retirement date can reference the provider package directly; the migration guide shows
  how. Both Azure provider packages are deprecated and receive no further updates.

## See also

- [MIGRATION-v2.md](https://github.com/cirreum/Cirreum.Runtime.Communications/blob/main/docs/MIGRATION-v2.md)
- [CHANGELOG.md](https://github.com/cirreum/Cirreum.Runtime.Communications/blob/main/docs/CHANGELOG.md)
- [Configuration Guide](https://github.com/cirreum/Cirreum.Runtime.Communications/blob/main/src/Cirreum.Runtime.Communications/CONFIGURATION_GUIDE.md)
