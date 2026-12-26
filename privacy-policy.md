# Popup Shield Privacy Policy

**Effective date: 26 December 2026**

Popup Shield helps reduce unwanted script-created popup windows and unsolicited new tabs. It provides global and per-website protection controls, local intervention counts and limited advert handling on supported websites.

**Privacy contact:** maths.pebble@outlook.com

## Information processed on your device

Popup Shield processes the following information locally to provide its protection features:

- Website origins and navigation destinations, to apply website-specific settings and identify unsolicited tabs.
- Genuine link-click events and link destinations, to distinguish intentional new tabs from unwanted openings.
- Popup intervention events, to display page and overall counts.
- Text and layout inside readable blank or `srcdoc` frames on supported websites, to identify a specific advert overlay.

Website content inspected for overlay detection is not retained or transmitted.

Popup Shield does not maintain a browsing-history log or retain raw link destinations, page paths, query strings, page titles, passwords, payment details or form input.

## Information stored locally

Popup Shield uses Chrome’s local extension storage for:

- The global protection setting.
- Per-website exceptions, identified by website origin.
- The overall popup/tab intervention count.

Temporary session storage contains tab and document identifiers, page counts, event bookkeeping and a hash of a clicked-link destination.

The destination hash supports one matching intentional tab opening. The exception remains valid for up to 1.5 seconds after a normal link click, or 10 seconds after a context-menu gesture. Associated records are cleared when used, when the source tab navigates or closes, or when the extension’s browser session ends.

The hash is temporary local bookkeeping and is not treated as anonymous information.

Upgrades from older versions may retain historical advert-request counts and timestamps. These contain no request URLs, are no longer updated or displayed, and are removed when the user confirms a statistics reset.

## How information is used

Information is used only to:

- Apply popup protection and website exceptions.
- Recognise intentional link openings.
- Identify supported unwanted advert behaviour.
- Display local intervention counts.
- Maintain reliable operation and prevent duplicate counting.

Information is not used for advertising, profiling, creditworthiness, lending or unrelated purposes.

## Transmission and sharing

The installed extension does not transmit the browsing information, website content, settings or counts it processes to the publisher or third parties.

Popup Shield has no analytics service, telemetry endpoint, advertising SDK, extension account system or remote filter-list downloads. Settings and counts are not synchronised through Chrome Sync.

The publisher does not sell extension user data.

Services operated independently by Chrome, Google or websites you visit are governed by their respective privacy policies.

## Permissions

Popup Shield uses:

- **Website access:** to apply protection across supported HTTP and HTTPS websites and provide per-website controls.
- **scripting:** to install bundled popup-protection, link-recognition and targeted-overlay scripts.
- **webNavigation:** to identify new tabs, their source frames and navigation destinations.
- **declarativeNetRequestWithHostAccess:** to block specific advert-loader requests on supported protected websites.
- **storage:** to retain local preferences, counts and temporary session records.

All executable extension code is included in the installed package.

## Your controls and retention

You can pause protection globally or disable it for individual websites.

Confirming **Reset statistics** clears page and overall counts and any retained historical request-count records. It preserves protection preferences and bookkeeping needed to prevent duplicate counting.

Preferences and overall counts remain until changed, reset where applicable, or removed with the extension. Session records are cleared when Chrome’s extension session ends.

Uninstalling Popup Shield removes its extension-managed storage. Separately created browser-profile copies or backups remain under your control. Reload open webpages after disabling or uninstalling the extension to discard previously injected scripts.

## Support correspondence

If you email the privacy or support contact, your email address, message and any information you choose to include are processed through the publisher’s email service to respond to your request.

Please do not send passwords, authentication tokens or unnecessary personal or browsing information.

## Limited Use

Popup Shield’s use of information complies with the Chrome Web Store User Data Policy, including its Limited Use requirements. Information is used only for the disclosed popup-protection functionality and related operation.

## Changes and contact

Changes to this policy will be published on this page with an updated effective date. Material changes to data handling will be disclosed before they take effect.

For privacy questions, contact **maths.pebble@outlook.com**.