# Changelog

## [Unreleased]

### Changed
- Dark mode: the app screens use Salesforce SLDS 2 colour hooks, so they follow Lightning dark mode. Orgs without it look the same as before. (2026-12-06 10:18 +03, #2225)

### Fixed
- Decimal credit values (for example 1.5 credits per SMS) are now kept in the SMS log and cached balance instead of being rounded to whole numbers. Upgrade step: deploy the updated package; the three number fields (Points Charged, Balance After, Cached Balance) now show 2 decimal places.

### Added
- Integration name and version sent with requests.

## [0.5.0] - 2026-03-20

### Added
- Admin UI with dashboard, settings, gateway, logs and help.
- Gateway login.
- SMS notifications for orders and cases.
- Flow Builder action.
- Templates, admin alert recipients and logs.
- Daily sync.
- English and Arabic support.
- Bulk SMS.
