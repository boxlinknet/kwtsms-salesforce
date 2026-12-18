# Changelog

## [Unreleased]

## [0.6.0] - 2026-12-20

### Changed
- Dark mode: the app screens use Salesforce SLDS 2 colour hooks, so they follow Lightning dark mode. Orgs without it look the same as before.

### Fixed
- The package now deploys to a Salesforce org and passes its tests (0.5.0 did not deploy). Sender ID and coverage lists are kept in a new KwtSMS Cache object; flows send after the record is saved.
- Lists of more than 200 numbers are sent through the kwtSMS bulk queue; before, they were not sent.
- A saved balance of zero no longer blocks sending: the app checks the kwtSMS balance (at most every 15 minutes) before it refuses a send.
- Decimal credit values (for example 1.5 credits per SMS) are now kept in the SMS log and cached balance instead of being rounded to whole numbers. Upgrade step: deploy the updated package; the three number fields (Points Charged, Balance After, Cached Balance) now show 2 decimal places.

### Added
- Integration name and version sent with requests.
- MIT LICENSE file.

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
