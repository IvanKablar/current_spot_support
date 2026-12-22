# Privacy Policy

Current Spot – Android, Wear OS, iOS, watchOS and macOS app. Last updated: 22 December 2026.

The same text is available at <https://currentspot.app/privacy>. German, Dutch, Swedish and Norwegian versions: <https://currentspot.app/privacy.de>, <https://currentspot.app/privacy.nl>, <https://currentspot.app/privacy.sv>, <https://currentspot.app/privacy.no>.

## 1. Data Controller

Controller in terms of the EU General Data Protection Regulation (GDPR) and other national data protection laws:

Ivan Kablar  
Carl-Sonnenschein-Straße 31  
65936 Frankfurt am Main  
Germany  
E-Mail: <ivankablar25@gmail.com>

## 2. Data Collection and Storage in the App

The Current Spot app stores the following data **locally on your devices**:

- **Access Data**: For Tibber your personal API token, for Octopus Energy your API key and your account number. On Android they are kept in the app's private storage, on Apple devices in the Keychain. Your watch receives what it needs to load data (see section 3.2).
- **Supply Point**: For Tibber the Home ID; for Octopus Energy the meter point numbers (MPAN/MPRN), the meter serial numbers, the supply address and the grid region.
- **Consumption and Costs**: Electricity and gas consumption, export, costs, bills, account balance and live readings, as far as your supplier provides them.
- **Electricity Price Data**: Current and forecasted prices — from your supplier (Tibber or Octopus Energy) when an account is connected, otherwise from public exchange prices.
- **History Archive (Octopus Energy only)**: On your phone, the app keeps your half-hourly electricity, gas and export values and the daily costs for up to ten years, so that you can still look at earlier periods. Account and meter numbers are stored in it only as hash values. “Disconnect account” deletes the archive.
- **App Preferences**: Your selected settings, e.g. price interval (hourly / 15-minute).
- **CarPlay Home Location (iOS, optional, opt-in)**: If you enable CarPlay home detection in the app settings, the GPS coordinates and radius of your home are stored locally in iOS system settings. This feature is off by default. See section 3.4 for details.
- **Diagnostic Log**: Technical events of the app, limited in size. It leaves your device only if you share it yourself (see section 11). Access data, account and meter numbers, postcodes, IP addresses and email addresses are masked when you share it.

The developer does not receive this data, apart from the few details named in sections 3.5 and 3.6. The app talks directly to your electricity supplier; data leaves your devices only in the cases described in section 3 or when you share something yourself. Your data is not sold and not used for advertising. No analytics or tracking services are used in the app.

**Security:** All internet connections are encrypted (HTTPS/TLS). On Android, other apps have no access to the app's private storage; on Apple devices, the Keychain protects your access data.

## 3. Third-Party Services

### 3.1 Tibber API

The app connects to the official Tibber API (`api.tibber.com`) to retrieve electricity prices, your consumption and your costs and, optionally, live power data from your Tibber Pulse.

- Sign-in: On iPhone and Mac you can sign in on Tibber's website inside the app. The app only reads the generated access token from that page; your password goes only to Tibber. The page's cookies stay in the app until you uninstall it.
- Data transmitted: Access token, Home ID.
- Data received: Electricity prices, price levels, consumption and costs, home information including the address, live power measurements.
- Purpose: Display prices, consumption and costs on your phone, watch and Mac.
- Legal basis: Art. 6 (1) (b) GDPR — processing necessary for the performance of a contract / requested service.
- Provider: Tibber AS, privacy policy at [tibber.com/en/privacy-policy](https://tibber.com/en/privacy-policy).

### 3.2 Synchronization Between Phone, Watch and Mac

**Android / Wear OS:** The app transfers access data, prices, consumption values and settings between phone and watch via the Google Play Services Data Layer. The watch receives your Tibber token or, with Octopus Energy, your API key and your account number, so that it can load data itself. The transfer runs over Bluetooth; without a Bluetooth connection it can run over the internet and Google servers, according to Google with end-to-end encryption. No user data is shared with Google beyond what is required for app functionality.

**iPhone / Apple Watch / Mac:** iPhone and Apple Watch exchange data via Apple WatchConnectivity. If you use iCloud, your Tibber token and the Home ID are stored in your iCloud Keychain, so that your other Apple devices can use them too; according to Apple, it is end-to-end encrypted. A few settings (e.g. surcharge and chart style) are synchronized via your iCloud storage. An Octopus API key stays on the device on which you entered it; the Apple Watch receives only short-lived access for live readings. None of this data is transmitted to the developer.

### 3.3 In-App Purchases (Android and Wear OS, Google Play)

On Android and Wear OS, optional donations, the premium subscription and the one-time premium purchase are processed by Google Play Billing. Current Spot never sees your payment details. The app receives confirmation from Google of which purchase is active and stores it on your devices. Google provides the developer with sales reports (e.g. order number, product, time, price, country or region, device model); they contain neither names nor payment details. Legal basis: Art. 6 (1) (b) GDPR. Privacy information: [policies.google.com/privacy](https://policies.google.com/privacy).

### 3.4 CarPlay & Location (iOS, optional)

The optional CarPlay features process additional data **exclusively locally on your iPhone**. No location or address data is transmitted to the developer or to Tibber; only the address lookup described below uses an Apple service.

- **CarPlay in-car display:** When your iPhone is connected to CarPlay, the app shows electricity prices and cheapest charging blocks on the car display, sourced from the local Tibber cache. *No additional network requests* are made for the CarPlay display.
- **Home geofence (opt-in, off by default):** If you enable the "cheap charging window at home arrival" notification in app settings, the app processes the GPS coordinates and radius of your home (manually entered by you or derived from your Tibber address via reverse geocoding). This data is **stored exclusively locally in iOS system settings** and does not leave your device, except in a backup of your iPhone (section 3.10). iOS monitors the home region via the Region Monitoring API — the app only receives a "region entered" event and does not know your location outside the home region.
- **"Always" location permission:** iOS requires this permission level for region monitoring to work in the background (app closed). The app uses it exclusively for this purpose — no continuous location tracking takes place.
- **Reverse geocoding of the address:** If you enter your address as text or use the address of your Tibber home, the app passes it to Apple's geocoding service. Apple processes the request according to the [Apple Privacy Policy](https://www.apple.com/legal/privacy/). The result (coordinates) is stored only locally.
- **Notifications for this feature:** The arrival alert is generated by your iPhone itself; no push token is transmitted to a server for it. The separately enabled server notifications are described in section 3.5.
- **Deleting data:** In App Settings → CarPlay → "Delete home" immediately removes all stored location data and stops region monitoring. Uninstalling the app also deletes this location data.
- **Legal basis:** Art. 6 (1) (a) GDPR (consent — opt-in in app settings) or Art. 6 (1) (b) GDPR (performance of the function you activated).

### 3.5 Server push: Live Activity auto-start, tomorrow-prices and Saving Session notifications (iOS)

This **optional, opt-in feature (off by default)** lets the "cheap electricity block" banner (Live Activity / Dynamic Island) start **automatically** at the right time and disappear again when the block ends, even when the app is not open. This requires minimal server-side processing. In addition, the **“tomorrow's prices” notification** (settings switch, can be turned off at any time) can be delivered via the same server — faster and more reliable than the local background fetch. With Octopus Energy and Premium, **notifications about Saving Sessions** also come via this server.

- **Transmitted & stored:** **anonymous push tokens issued by Apple**, a **random installation ID** generated by the app, a scheduled time, the **public** electricity-block data (block start/end, average price), your **electricity price zone** (e.g. DE-LU or SE3 — a coarse region, not an address), for Saving Sessions your **grid region** (e.g. GB-A), **calculation values** derived from your tariff (to estimate the block price server-side) and your chosen **lead time**. **No** Tibber token, **no** Octopus API key, **no** Home ID, **no** account or meter number, **no** identity, **no** consumption data.
- **Where:** stored with **Cloudflare, Inc.**; the start signal is delivered via **Apple Push Notification service (APNs)**.
- **Public price data:** to compute the block, the server fetches **public spot prices** from electricity market data sources. **No user data** is transmitted in the process.
- **Anonymity:** neither the developer nor Cloudflare can link the token to your identity — only Apple can resolve it to a device. No email, name or account is involved. For the IP address, see section 3.9.
- **Retention:** block entries are kept for **up to 36 hours after the block ends** (technical diagnostics) and then deleted automatically. The registrations for auto-start, tomorrow's prices and Saving Sessions are stored until you **turn the respective function off** — at which point they are deleted server-side. Uninstalling without turning them off: a registration is deleted as soon as Apple reports its token as invalid. Technical server logs are deleted after 48 hours. A record of the push tokens used (installation ID, token, price zone, time) helps with troubleshooting: superseded entries are deleted after 90 days, the most recent entry once auto-start and tomorrow's prices are turned off.
- **Legal basis:** Live Activity auto-start: Art. 6 (1) (a) GDPR (consent — opt-in). Tomorrow-prices and Saving Session notifications via server: Art. 6 (1) (b) GDPR (delivery of the notification you requested; switch off = server-side deletion of the registration). Cloudflare: [Privacy Policy](https://www.cloudflare.com/privacypolicy/); Apple/APNs: [Privacy Policy](https://www.apple.com/legal/privacy/).

### 3.6 In-App Purchases: Premium (Apple App Store)

The app offers an optional premium subscription and a one-time premium purchase. Purchase, payment and management are handled entirely by **Apple** (App Store). The developer receives **no payment or identity data** — only the technical confirmation of your purchase status.

- **Stored locally:** the current purchase status on your device; the Apple Watch receives it from the iPhone.
- **Anonymous account identifier:** on purchase the app generates a random identifier (UUID) that is stored in your personal iCloud keychain and passed to Apple with the purchase. It contains no identity data and serves solely to restore your purchase across your devices.
- **Stored on the server:** Apple informs the developer's server (hosted by Cloudflare) about purchases, renewals, cancellations and refunds. The server stores this random identifier, Apple's transaction number, the product, the status and the expiry date, so that your premium status can be verified. No name, no email address and no payment data are included. The entries are kept as long as the purchase can be restored; we delete them earlier on request.
- **Managing & cancelling:** a subscription at any time via "Manage subscription" in the app or in the App Store settings of your Apple account.
- **Legal basis:** Art. 6(1)(b) GDPR (performance of contract). Payment processing by Apple: [Apple Privacy Policy](https://www.apple.com/legal/privacy/).

### 3.7 Octopus Energy (Great Britain)

If you connect an Octopus Energy account, the app talks directly to the servers of Octopus Energy (`api.octopus.energy`, `api.oegb-kraken.energy`, `api.backend.octopus.energy`).

- Sign-in: You enter your API key and your account number. On the iPhone you can also sign in on the Octopus Energy website inside the app; the app only reads the API key and the account number from that page, and your password goes only to Octopus Energy. The page's cookies stay in the app until you uninstall it.
- Data transmitted: API key, account number, meter point numbers (MPAN/MPRN), meter serial numbers and your postcode (for the grid region and the solar estimate). Only when you trigger or enable it yourself: joining a Saving Session, booking or cancelling a Happy Hour, commands to your car or charger.
- Data received: Supply address, tariffs and contracts, half-hourly electricity and gas consumption and export, costs, bills, account balance and payment schedule, Saving Sessions and Happy Hours, name and type of a connected car or charger with its charging sessions, live readings from a Home Mini.
- Not requested: Name, email address, phone number and bank details. They can only appear in a bill that you open as a PDF.
- Purpose: Display of prices, consumption, costs and bills, and the actions you trigger yourself.
- Legal basis: Art. 6 (1) (b) GDPR — processing necessary for the performance of a contract / requested service.
- Disconnecting: “Disconnect account” in the app settings deletes the access data, the stored account data and the history archive. The API key itself remains valid at Octopus Energy until you have it replaced there.
- Provider: Octopus Energy, privacy policy at [octopus.energy/policies/privacy-policy](https://octopus.energy/policies/privacy-policy/).

### 3.8 Push Notifications on Android (Firebase Cloud Messaging)

For notifications about tomorrow's prices, Saving Sessions and Happy Hours, the Android app uses Firebase Cloud Messaging, a service of Google. The server only sends a wake-up signal; your phone loads the data and writes the notification itself.

- **Processed by Google:** a random installation ID that Firebase assigns to the app when it is first started, the app version, device model, Android version and installation source, and the topics your phone has subscribed to: your electricity price zone (e.g. DE-LU) for tomorrow's prices, your grid region for Saving Sessions and Happy Hours. No access data, no account or meter number, no consumption data.
- **No device list at the developer:** the server sends to a topic, not to individual devices. It does not know who has subscribed.
- **Turning off and retention:** if you turn the notification off in the app, your phone unsubscribes from the topic. According to Google, the installation ID is kept until its deletion is requested, and is then removed within 180 days.
- **Legal basis:** Art. 6 (1) (b) GDPR (delivery of the notification you requested) and Art. 6 (1) (f) GDPR (legitimate interest in reliable delivery). Google is certified under the EU-U.S. Data Privacy Framework including the UK extension. Privacy information: [firebase.google.com/support/privacy](https://firebase.google.com/support/privacy).

### 3.9 Public Data Sources and the Developer's Server

Some data comes from public sources, regardless of your account:

- **Sources:** the developer's server (exchange prices and general app settings, hosted by Cloudflare), Energy-Charts by Fraunhofer ISE (exchange prices and electricity mix), the Carbon Intensity API (CO₂ values for Great Britain) and National Gas (calorific value of gas).
- **Transmitted:** only the price zone, grid region or country and a date. No access data, no account or meter number, no consumption data.
- **IP address:** as with every request on the internet, the operators technically see your IP address. On the developer's server it is used to prevent abuse, and it can remain in Cloudflare's technical logs for up to 7 days.
- **Legal basis:** Art. 6 (1) (b) GDPR (display of the data you requested) and Art. 6 (1) (f) GDPR (legitimate interest in secure operation). Cloudflare: [Privacy Policy](https://www.cloudflare.com/privacypolicy/).

### 3.10 Phone Backup

**Android (from app version 2.1):** If backup is switched on in your phone's settings, Android saves only the history archive (see section 2) in your Google account and transfers it when you set up a new phone. Access data, settings and all other app data are excluded. In older app versions, the backup can contain all app data, including the Tibber token.

**iPhone:** The app's data can be part of your iCloud backup or of a backup on your computer. Your settings and Apple's rules apply.

These backups belong to your Google or Apple account, and you can delete them there. The developer has no access to them.

## 4. Website Hosting

The website currentspot.app is hosted on **Cloudflare Pages** (Cloudflare, Inc., 101 Townsend St, San Francisco, CA 94107, USA). When you visit the site, Cloudflare automatically processes technical information (e.g. IP address, browser, timestamp) for the purpose of delivering the site and preventing abuse. Legal basis: Art. 6 (1) (f) GDPR (legitimate interest in secure operation). International transfer is covered by the EU-U.S. Data Privacy Framework. Cloudflare's privacy policy: [Cloudflare Privacy Policy](https://www.cloudflare.com/privacypolicy/).

## 5. Cookies and Visit Counter

The website currentspot.app does **not** use any tracking pixels, third-party advertising, social plug-ins or external analytics services. It stores the following in your browser:

- **Language and region** (cookies `lang` and `cs_region`): are set only when you choose a language or region yourself, and remember your choice for one year.
- **Display** (`cs_theme`, local storage): remembers whether you chose the light or dark display.
- **Visit counter** (`cs_visited` and `cs_seen_pages`, local storage): the website counts how often its pages are viewed and from which countries visits come. So that a visit is not counted as new twice, your browser remembers which pages it has already opened. Only totals are stored on the server (hosted by Cloudflare) — no IP address, no visitor ID, no profile.

You can delete these entries in your browser at any time. Legal basis: Art. 6 (1) (f) GDPR (legitimate interest in a working website and in knowing how often it is used). Apart from this, only the technically necessary server logs described in section 4 are processed.

## 6. Data Retention

In-app data is retained only while the app is installed; “Disconnect account” deletes your access data and the history archive at any time. Uninstalling the app deletes its data from your device, with two exceptions: On Apple devices, entries in the Keychain (e.g. access data) remain, so disconnect the account in the app first. And a backup of your phone (section 3.10) remains until you delete it in your Google or Apple account.

Apart from the registrations, purchase records and logs described in sections 3.5, 3.6 and 3.9, the developer does not retain any user data on servers.

## 7. Your Rights (GDPR)

You have the following rights with regard to your personal data:

- Right of access (Art. 15 GDPR)
- Right to rectification (Art. 16 GDPR)
- Right to erasure (Art. 17 GDPR)
- Right to restriction of processing (Art. 18 GDPR)
- Right to data portability (Art. 20 GDPR)
- Right to object (Art. 21 GDPR)

To exercise these rights, please contact <ivankablar25@gmail.com>. You can withdraw consent at any time with effect for the future. Because your app data is stored on your devices and not with the developer, you can also exercise most rights yourself: change your home selection, disconnect the account or uninstall the app. If you live in the United Kingdom, you have the same rights under the UK GDPR.

## 8. Right to Lodge a Complaint

You have the right to lodge a complaint with a supervisory authority. In the United Kingdom, this is the ICO ([ico.org.uk](https://ico.org.uk)).

## 9. Children

The app is not intended for children under 16. We do not knowingly collect personal data from children.

## 10. Tracking (Apple App Tracking Transparency)

The app does not use the Apple Identifier for Advertisers (IDFA), does not track users across apps or websites owned by other companies, and does not request the App Tracking Transparency permission. No advertising or analytics SDKs are integrated.

## 11. Voluntary Information: Email Address, Beta Tests and Diagnostic Logs

If you voluntarily sign up as a tester (TestFlight or Google Play) or share your email address with us by other means (e.g. via social media), we process it to provide beta access and to keep you informed about the app.

- **Data processed:** your email address (and, where applicable, the name or display name you provide).
- **Purpose:** sending the test invitation, notices about new versions, the heads-up for the official launch, and occasional product updates about Current Spot.
- **Legal basis:** Art. 6 (1) (a) GDPR (your explicit consent).
- **Use:** exclusively by the data controller named in Section 1. No sharing or sale to third parties, no use for advertising of third-party products.
- **TestFlight and Google Play:** the beta runs via Apple TestFlight or Google Play. For Google Play, your email address is on a tester list. Apple and Google process the tester data involved as independent controllers under the [Apple Privacy Policy](https://www.apple.com/legal/privacy/) and the [Google Privacy Policy](https://policies.google.com/privacy).
- **Diagnostic logs and screenshots:** if you send us a diagnostic log or a screenshot, we use it only to find the problem and delete it when it is no longer needed for that, or earlier on request.
- **Withdrawal:** you can withdraw your consent at any time, informally (e.g. by email or a brief "stop" reply). We will delete your address promptly. The lawfulness of processing carried out before withdrawal remains unaffected.
- **Retention:** until withdrawal or until the purpose no longer applies (e.g. end of the beta program).

## 12. Changes to This Policy

We may update this privacy policy from time to time. The date at the top of this page reflects the last update. Material changes will be announced in the app.

## Contact

For questions about data privacy, use the e-mail address in section 1. You can also open an issue at <https://github.com/IvanKablar/current_spot_support/issues>. Issues are public, so please do not post personal data there.
