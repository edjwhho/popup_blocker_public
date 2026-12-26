# Popup Shield privacy policy

Effective date: 26 December 2026. Applies to version 0.4.0 and later of the Popup Shield Chrome extension.

Popup Shield reduces supported script-created popups and unsolicited new tabs, with global and per-website controls. It also applies a small set of local rules for previously observed advert requests and overlays on supported websites.

Chrome Web Store requires a privacy policy because this extension handles user data on your device (website origins, navigation targets and related local settings), even though that data is not sent to the developer.

Hosted page: use the GitHub Pages URL for this repository after Pages is enabled (see README).

## What information is handled

Popup Shield processes website origins, navigation targets and genuine link clicks on your device to decide whether protection is enabled and whether a new tab matches an intentional link. On two supported websites, it inspects text and layout inside readable blank/srcdoc advert frames to identify a specific overlay. Frame contents are not retained or transmitted. This access does not mean every popup, advertisement or unsafe website can be identified.

## Information stored on your device

- Local extension storage: global protection setting, website exceptions identified by origin (scheme, hostname and port), and an overall popup/tab intervention count.
- Session extension storage: tab/document identifiers, page counts, bounded event bookkeeping and a short-lived digest of a clicked link destination. A digest is used instead of storing the full destination URL. Intent expires after 1.5 seconds, or 10 seconds for a context-menu gesture, and is cleared when used, on navigation or when its source tab closes.
- Upgrades from versions 0.3.2–0.3.5 may retain historical advert-request counts and timestamps. These records contain no request URLs, are no longer updated or included in displayed totals, and are cleared by a confirmed statistics reset.

The extension does not retain a browsing-history log, raw link URLs, page paths, query strings, page titles, frame text, passwords, payment information or form input. The digest is not presented as anonymous data; it is temporary local bookkeeping.

## How the information is used

Data is used only to provide Popup Shield's disclosed popup-protection features: applying or pausing protection, allowing a matching tab after a genuine link click, counting local interventions, and applying the bundled advert request/overlay rules on supported protected websites.

It is not used for advertising, analytics, personalisation, lending, sale or any purpose unrelated to those features. This use is intended to comply with the Chrome Web Store User Data Policy, including Limited Use requirements.

## Transmission and sharing

Popup Shield has no server, analytics, advertising SDK, remote filter downloads, account system or telemetry endpoint. The extension does not transmit the information it processes to the developer or third parties, and does not sell user data. It does not use Chrome Sync to store settings or counts.

Browser and account services operated by Google are separate from this extension. Because there is no developer transmission of extension data, there is no developer-operated network encryption of that data. Local storage is Chrome's extension storage on your device.

## Permissions

- Website access on HTTP and HTTPS pages: apply protection automatically and read the origin needed for website-specific controls. Chrome restricts some pages.
- `scripting`: install the bundled page guard and isolated-world bridge/link listeners.
- `webNavigation`: identify a new tab's source and destination so unexpected tabs can be closed while recorded intentional links can be allowed.
- `declarativeNetRequestWithHostAccess`: block the bundled, narrowly targeted advert requests on supported protected websites without uploading network activity.
- `storage`: retain local settings and counters and temporary session bookkeeping.

## Your controls and retention

Use the global switch to pause protection or the website switch to make an exception. Existing settings and counts remain until changed or cleared. Confirming Reset statistics clears page/overall counts and historical request-count records while preserving settings and replay protection. Session records are cleared when Chrome's extension session ends. Removing the extension removes its extension-managed storage; separately created backups or browser-profile copies remain under your control. Refresh open pages after disabling or removing the extension to discard injected code.

## Support and policy changes

Public support and privacy contact: **maths.pebble@outlook.com**.

If you email support, your message, email address and any information you choose to include will be handled through the publisher's email service to respond to your request. Do not send passwords, private browsing details or other unnecessary personal information. Support correspondence is separate from extension processing.

Changes to this policy will be published at the same policy location with an updated effective date. Material changes to extension data handling will be disclosed before they take effect.