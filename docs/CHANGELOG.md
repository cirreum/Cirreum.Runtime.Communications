# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [3.0.0] - 2026-12-14

### Breaking

- The extension methods (`AddEmailServices()` and `AddSmsServices()`) moved from the `Microsoft.AspNetCore.Hosting` namespace to
  `Cirreum.Runtime`. The package does not use ASP.NET Core, and `Cirreum.Runtime` is the namespace an
  application already imports for `DomainApplication`. See `MIGRATION-v3.md`.

### Updated

- Updated NuGet packages (.NET 10.0.16 security servicing wave).

## [2.0.2] - 2026-12-02

### Updated

- **`Cirreum.Communications.Email.SendGrid`** — `1.0.28` → `1.0.29`. Sending an email no longer
  throws a `NullReferenceException`, and headers, custom arguments and template data reach the
  recipients' personalization.

## [2.0.1] - 2026-12-02

### Updated

- Updated `Cirreum.Communications.Sms.Twilio` to 1.0.39.

## [2.0.0] - 2026-12-02

### Removed

- **The Azure Communication Services providers are no longer registered.** `AddEmailServices()`
  registers SendGrid only and `AddSmsServices()` registers Twilio only. The package no longer
  references `Cirreum.Communications.Email.Azure` or `Cirreum.Communications.Sms.Azure`.
  Microsoft is retiring Azure Communication Services email and SMS on September 30, 2028.

### Breaking

- **`Email.Azure` and `Sms.Azure` configuration sections are no longer read.** Instances
  configured under `Cirreum:Communications:Providers:Email.Azure` or `...:Sms.Azure` are not
  registered, and no warning is logged for them. An `IEmailService` or `ISmsService` that was
  supplied by one of those instances is no longer resolvable. See
  [MIGRATION-v2.md](MIGRATION-v2.md).
- **`EmailResult.CirreumelationId` is now `EmailResult.CorrelationId`**, through
  `Cirreum.Communications.Email` 1.0.114.

### Updated

- Updated `Cirreum.Communications.Email.SendGrid` to 1.0.28.

## [1.0.33] - 2026-11-29

### Updated

- Updated NuGet packages (.NET 10.0.15 servicing wave).

## [1.0.32] - 2026-10-25

### Updated

- Updated NuGet packages.

## [1.0.31] - 2026-08-29

### Updated

- Updated NuGet packages.

## [1.0.30] - 2026-08-25

### Updated

- Updated NuGet packages.

## [1.0.29] - 2026-08-20

### Updated

- Updated NuGet packages.

## [1.0.28] - 2026-08-04

### Updated

- Updated NuGet packages (Cirreum spine 4.2.0 wave repins).

## [1.0.27] - 2026-07-29

### Updated

- Updated NuGet packages.

## [1.0.26] - 2026-07-20

### Updated

- Updated NuGet packages.

## [1.0.25] - 2026-07-19

### Updated

- Updated NuGet packages.

## [1.0.24] - 2026-07-09

### Updated

- Updated NuGet packages.

## [1.0.23] - 2026-07-04

### Updated

- Updated NuGet packages.

## [1.0.22] - 2026-05-10

### Updated

- Updated NuGet packages.

## [1.0.21] - 2026-05-01

### Updated
- Updated NuGet packages.

