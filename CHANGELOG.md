# Changelog

## [0.7.0] - 2026-12-24

### Added

- Call `resume` on the subscription resource to revoke a scheduled cancellation before it takes effect. Check the resulting schedule with subscription inquiry.
- Register `onSubscriptionUpdate` for price changes and `onSubscriptionCancellationSchedule` for scheduled cancellation changes. Existing exact-name registrations remain supported.
- `WebhookHandler::EVENT_TYPES` and `WebhookEventType::cases()` now list seven events. Include both new subscription events in exhaustive handlers.
- Supply ordered access tokens and `restrictAccessToken` for checkout. An explicit false value allows other payment methods.

## [0.6.0] - 2026-11-25

### Added

- Expose subscription event details in order inquiry, scheduled cancellations, and top-up and repayment details in subscription inquiry.
- Expose MPP fields in order creation and inquiry, the merchant ID in refund inquiry, and user currency in payment method configuration.

## [0.5.0] - 2026-11-04

### Changed

- **Breaking Wallet response model:** generated `WalletInquiryResponse` declares only `paymentOptions`; replace typed top-level `network`, `asset`, `payTo` usage with an explicitly selected nested `WalletInquiryResponse_PaymentOption`. Optional `decimals` distinguishes zero from missing/null.
- Signed responses, executable README examples and local HTTP contract E2E cover the new optional array. Existing Sandbox/x402 consumers select the configured network. This release intentionally removes the old typed fields under the approved pre-1.0 version policy.


## [0.4.0] - 2026-10-21

### Added

- `onEvent(string, callable)` explicitly registers custom webhook names and receives the complete verified notification. Unknown unregistered events still fail. Built-in names use dedicated registration methods; invalid callable types retain PHP's native `TypeError`.

## [0.3.0] - 2026-09-04

### Added

- Added typed `topupInfo` request and response models to `subscription()->update()` for charging a current-period add-on while preserving the subscription billing schedule.

## [0.2.0] - 2026-08-27

### Changed

- Lower the minimum runtime to PHP 8.0 while keeping one Composer package for PHP 8.0 through PHP 8.5.
- Preserve documented environment constants and backed-value helpers through PHP 8.0-compatible value objects.
- Extend CI and package smoke coverage to the minimum and current PHP runtimes.

### Compatibility note

- `Environment` and `WebhookEventType` are value objects rather than native `BackedEnum` implementations so one source package remains parseable on PHP 8.0. Constant-based SDK configuration and the documented value helpers are preserved; enum reflection, `instanceof BackedEnum`, and direct enum-case property access on constants are not.
- Types that used PHP 8.1 `readonly` syntax are mutable at the language level on the PHP 8.0-compatible codebase. Consumers should continue to treat SDK configuration and value objects as immutable after construction.

## [0.1.0] - 2026-08-22

### Added

- Initial PHP SDK beta with order, refund, subscription, merchant configuration, payment-method configuration, wallet, and webhook capabilities.
- OpenAPI-generated DTOs, shared vector tests, README executable examples, package validation, and real sandbox E2E archive support.
