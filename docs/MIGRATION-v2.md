# Cirreum.Runtime.Communications v2.0.0 — Migration Guide

> **From:** v1.x &nbsp;•&nbsp; **To:** v2.0.0

## Why v2

Microsoft is retiring Azure Communication Services email and SMS on September 30, 2028, and the
services are closed to new customers. v2 removes the two providers built on them, so the package
no longer carries a dependency that cannot be adopted and will stop working.

---

## Breaking Changes — Find/Replace Table

### Provider registration

| v1.x | v2.0 | Notes |
|---|---|---|
| `AddEmailServices()` registers SendGrid and `Email.Azure` | Registers SendGrid | |
| `AddSmsServices()` registers Twilio and `Sms.Azure` | Registers Twilio | |
| References `Cirreum.Communications.Email.Azure` | Not referenced | Types from that package are no longer available transitively |
| References `Cirreum.Communications.Sms.Azure` | Not referenced | Types from that package are no longer available transitively |

### Configuration

| v1.x | v2.0 | Notes |
|---|---|---|
| `Cirreum:Communications:Providers:Email.Azure` | Not read | Instances are not registered; no warning is logged |
| `Cirreum:Communications:Providers:Sms.Azure` | Not read | Instances are not registered; no warning is logged |

### Email result

| v1.x | v2.0 | Notes |
|---|---|---|
| `EmailResult.CirreumelationId` | `EmailResult.CorrelationId` | Spelling correction, from `Cirreum.Communications.Email` 1.0.114 |

---

## Migration Walkthrough

An application that has no `Email.Azure` or `Sms.Azure` configuration section needs step 1 only.

### 1. Update the package reference

```xml
<PackageReference Include="Cirreum.Runtime.Communications" Version="2.0.0" />
```

### 2. Move each Azure instance to the remaining provider

Re-create each `Email.Azure` instance under `SendGrid` and each `Sms.Azure` instance under
`Twilio`, keeping the instance key so keyed resolution is unchanged.

```json
// Before
"Email.Azure": {
  "Instances": {
    "default": { "Name": "azure-email-connection", "MaxRetries": 3 }
  }
}

// After
"SendGrid": {
  "Instances": {
    "default": { "Name": "sendgrid-api-key", "MaxRetries": 3, "SandboxMode": false }
  }
}
```

```json
// Before
"Sms.Azure": {
  "Instances": {
    "default": { "Name": "azure-sms-connection", "From": "+1234567890", "MaxRetries": 3 }
  }
}

// After
"Twilio": {
  "Instances": {
    "default": { "Name": "twilio-connection", "From": "+1234567890", "MaxRetries": 3 }
  }
}
```

### 3. Replace the connection strings

The secret each `Name` points to changes format with the provider.

| Provider | Connection string |
|---|---|
| SendGrid | `SG.your-api-key` |
| Twilio | `AccountSid=AC...;AuthToken=your-auth-token` |

### 4. Remove the old sections and secrets

Delete the `Email.Azure` and `Sms.Azure` sections and their connection strings. They are ignored
if left in place.

### 5. Verify

```powershell
dotnet build
```

Start the application and confirm `IEmailService` and `ISmsService` resolve, including any keyed
instances.

---

## Continuing to use an existing Azure Communication Services resource

An application that must keep sending through an existing resource until the retirement date can
reference the provider package directly and register it alongside this package:

```csharp
builder.AddEmailServices();
builder.RegisterServiceProvider<
    AzureEmailRegistrar,
    AzureEmailSettings,
    AzureEmailInstanceSettings,
    AzureEmailHealthCheckOptions>();
```

The same applies to `AzureSmsRegistrar` with `AddSmsServices()`. Both provider packages are
deprecated and receive no further updates.

---

## What Didn't Change

- `AddEmailServices()` and `AddSmsServices()` keep their signatures.
- `IEmailService` and `ISmsService`, and how default and keyed instances are resolved.
- SendGrid and Twilio configuration, health checks and bulk settings.

---

## Downstream Package Impact

| Package | Required Update | Notes |
|---|---|---|
| `Cirreum.Communications.Email.Azure` | None | Deprecated; final version 1.1.5 |
| `Cirreum.Communications.Sms.Azure` | None | Deprecated; final version 1.1.6 |
