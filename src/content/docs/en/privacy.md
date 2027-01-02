---
title: Privacy Policy
description: DingHai Privacy Policy covering what data the app handles, what it is used for, where it is stored, who can see it, and what you control.
---

DingHai does not use advertising or third-party analytics services. You may choose to use a DingHai account with Sign in with Apple; local anchor watch requires no account and does not depend on DingHai servers.

<p class="meta">Effective date: January 2, 2027</p>

## 1. Scope

This policy applies to the DingHai app for iOS and iPadOS, named TrueHelm on devices set to English, and to the privacy and support pages on this website.

## 2. What data DingHai handles and why

- <strong>Location:</strong> While you use the map in the foreground, and during an anchor watch, route guidance, an underway watch, track recording, or after you mark a person overboard, DingHai obtains the device's location (including precise location) according to the location permission you have granted, and also uses the vessel position from the onboard data source you select. Except for foreground map use, this continues while the device is locked or you are in another app, until you end that task or the MOB alarm; guidance stops using location on arrival. The position is used to place the anchor, calculate the distance to it, determine whether the boat is outside the alarm radius, draw tracks, guide you along a route, and alert you to risks such as a potential anchor drag. Ending one of these does not stop location still in use by another.
- <strong>Anchor-watch records:</strong> Each anchor watch is saved as one record, including the anchor point, alarm radius, start and end times, the position fixes of the anchor-watch track and the watch status derived from them, your alarm acknowledgements, the identifier and name of the device that started the watch (which may be a vessel name in older records), and the record name and any photo you explicitly add. Records are used to view an anchor watch in progress and your anchor-watch history.
- <strong>Tracks:</strong> Voyage tracks you explicitly record or import from a GPX file, including the alarms that went off while recording (alarm text may contain other vessels' names or MMSIs), and the positions received from AIS vessels you track, used to show tracks and track history. The particulars these vessels broadcast (name, call sign, IMO number, ship type, length, and beam) are also kept, to identify each vessel; they remain after you stop tracking a vessel, until all of its positions are deleted.
- <strong>Wind and pressure:</strong> During an anchor watch or track recording, DingHai saves wind and pressure from your selected onboard data sources, together with what the weather forecast already on this device at the start predicted for each hour along the way, including your position at that hour, wind, gusts, pressure, and wave height. All of this is synced and deleted with that record; what is uploaded contains no data source address or name. DingHai also keeps recent readings from your selected barometer.
- <strong>Watch logs:</strong> Start and end times, interruptions, and alarms for anchor and underway watches; alarm text may contain other vessels' names or MMSIs. Only the current watch and the most recently ended anchor watch and underway watch are kept; they cannot be deleted individually in the app.
- <strong>Vessel details:</strong> The safety depth, draft, height above waterline, required clearance, length, beam, and MMSI you enter in "Vessel", used for charts, route checks, and close-encounter estimates, and to keep your own vessel out of AIS targets.
- <strong>Map marks:</strong> Marks you save or import from a GPX file, including their position, name, kind, and any note, used to show them on the map.
- <strong>Search:</strong> Coordinates and map links you type or explicitly paste are parsed on the device; results you select are saved as recent searches.
- <strong>Onboard data sources:</strong> After you add a Signal K or NMEA 0183 data source, DingHai receives onboard data from it, such as vessel position, heading, speed over ground, wind, and depth, for marine features including anchor watch. DingHai saves the data source's address, the name you set, and any Signal K username and password you enter, or the access token the server returns after you request access; a vessel name reported by a Signal K data source is used on this device.
- <strong>Account information:</strong> Sign in with Apple is optional. After you sign in, DingHai processes the user identifier Apple provides to DingHai and the DingHai account identifier associated with it, a device identifier, platform, and system-provided device name, sign-in session information, and an encrypted Apple authorization credential (used only to ask Apple to revoke authorization when you delete the account); when sync is on, this also includes the push token used to send alerts to this device. DingHai does not request your name or email address from Apple when you sign in, and never asks for or stores your Apple ID password.
- <strong>Diagnostic reports:</strong> System-generated crash and performance reports used for troubleshooting; see Section 7.

## 3. Where data is stored

### Your device

Location processing, distance decisions, and alarms for local anchor watch run on the device. Local anchor watch can continue when the account, network, or DingHai servers are unavailable.

Anchor-watch records, photos, tracks, wind and pressure (including the forecasts saved with records), watch logs, map marks, recent searches, data source settings, and display preferences are stored in the app's local data; Signal K login information and DingHai sign-in credentials are stored in the device Keychain. DingHai does not sync anchor-watch records through iCloud or CloudKit. Recent barometer readings, watch logs, recent searches, and data source settings are kept only on this device; they are not uploaded to DingHai servers or synced through the DingHai account. System backups of your device may include the local data above, but not watch logs, recent barometer readings, or voice messages.

### DingHai servers

DingHai servers run on Cloudflare. After you sign in, the servers store the account information listed in Section 2.

When you're signed in and "Sync Anchor-Watch Records" is on (the default), anchor-watch records on this device that are assigned to the current account are uploaded to DingHai servers, including an anchor watch in progress, the position fixes of its track, and the wind, pressure, and forecasts saved with it; record names, photos, and deletions are uploaded as well. These records are synchronized to other devices on the same account that have sync on. Anchor-watch records on this device that are not yet assigned to any account are assigned to the current account and uploaded. Anything that can't be uploaded yet stays on this device and is retried later. DingHai does not automatically remove anchor-watch records from its servers after a set period; you can remove them by deleting a record or deleting the account (see Section 6).

After you sign in, when DingHai servers receive your addition or removal of a port favorite or AIS vessel tracking, they store the port identifier or vessel MMSI and a record of that addition or removal, to sync these favorites and tracking across devices signed in to the same account; these records contain no positions or tracks. Favorites and tracking from before you signed in, and those vessels' particulars, stay on this device and are uploaded only if you move them to the account on the account screen. A removal does not delete earlier records; these records are kept until you delete the account and are deleted with it.

After you sign in, DingHai servers store the position and category of each chart object kept as a favorite in your account, for sync within the account, but not its name or other chart attributes. When the servers accept a removal from favorites, they clear the position and category from the sync service and keep only a deletion record without those details. Deleting your account also removes this sync data.

After you sign in, tracks on this device that do not belong to another account are assigned to the current account and uploaded to DingHai servers automatically, including tracks recorded or imported from GPX files before you signed in. While a track is being recorded, its new positions are uploaded every few minutes whenever this device is online, including while it is locked or you are in another app. If you sign out, switch accounts, or delete your account while recording, that track is not uploaded to any other account. Turning off "Sync Anchor-Watch Records" does not stop track sync. The track name (if any), start and end times, positions, the time and type of source of each position, and the wind, pressure, forecasts, and alarms saved with the track are used for sync across devices signed in to the same account. When the servers accept a deletion, they clear the track name, positions, wind, pressure, forecasts, and alarms, retaining only sync records without those details. Deleting the account also removes its track data from the sync service.

After you sign in, positions received from vessels tracked in your account are uploaded to DingHai servers automatically, including the vessel MMSI, position, receipt time and any report time, type of onboard data source, and any track name you give. These data are used for sync across devices signed in to the same account. After the servers receive a request to stop tracking a vessel, they no longer accept new positions for that tracking period. Rejected requests leave only sync records that contain no position data. If the logbook has a track of the vessel, stopping tracking does not delete previously stored positions; if it has none, stopping tracking deletes the few positions that remain. Deleting the track clears its positions and name.

These vessels' particulars, with the time they were last received, are also uploaded automatically and sync across devices signed in to the same account; the servers keep only the current values. Once your account neither tracks a vessel nor has any of its positions, the servers clear its particulars, leaving only the MMSI. When you delete your account, the servers also remove its tracked-vessel positions and particulars.

After you sign in, the settings in "Vessel" and "Units & Bearing" are uploaded to DingHai servers automatically and sync across devices signed in to the same account, including what you entered before signing in. Turning off "Sync Anchor-Watch Records" does not stop this sync. The servers keep only each setting's current value and when it was changed, until you delete your account. Display preferences such as chart layers and appearance are kept only on this device and are not uploaded.

DingHai servers store the position, name, kind, creation time, and any note of a mark accepted for sync. For a route plan, they store its final waypoints in order, names and notes you enter, and passage settings. A waypoint can represent a vessel position chosen as the start, a snapped point, or an automatically planned turn. These data are used for sync within your account. Route plan sync does not include a live position feed, tracks, chart attributes, or safety reports.

The same storage and deletion rules apply to marks and route plans in your account, whether newly created, imported from GPX files, or moved into the account by you from this device. The sync service provides only the current contents of marks and route plans, not earlier versions. After the servers accept a deletion, they clear the corresponding content from the sync service and retain only sync records that do not contain that content. Deleting the account also removes the account's mark and route plan data from the sync service. Short-term platform disaster-recovery backups, if any, may still contain replaced or deleted synced content, not only route plans.

Diagnostic reports are also sent to DingHai servers (see Section 7). For troubleshooting, DingHai servers have Cloudflare's request logging turned on, which can record the time and URL of a request; the URL can contain a record or account identifier.

### Apple services

- Device location, notifications, and Live Activities use Apple system services, including Core Location, UserNotifications, and ActivityKit.
- The chart coverage map and the sea area map use MapKit: when you view a chart coverage map or pick sea areas to download in “Offline Data”, DingHai requests the map of the area shown from Apple Maps services. When an anchor watch starts, DingHai sends the anchor coordinates to Apple Maps services to look up a nearby place name as the anchor-watch record's automatic name; when a track that did not follow a route, or did not reach the route's destination, ends, it also sends the coordinates of where the track began and ended, to look up place names as the track's automatic name.
- Account sign-in uses Sign in with Apple; cross-device alerts are sent through the Apple Push Notification service (APNs).

Apple's own privacy policy applies to its processing through those services.

### Data downloads and onboard data sources

The DingHai Basemap, satellite imagery, vector charts, and raster charts are read and rendered on the device by MapLibre. To obtain this data and tidal data, DingHai connects to:

- <strong>resources.dinghai.app:</strong> when you open and browse the map, check a route, or get weather forecasts and navigational warnings; when you download sea areas, tidal data, or port data; and when you open “Offline Data” or check for updates there. Forecasts are requested for the waters you view, those near your boat, or those your route crosses; navigational warnings update automatically.
- <strong>The URL you enter and its redirect destinations:</strong> when you choose "Download from Address" for charts or tidal data.

Checking or updating downloaded data also accesses the corresponding sources. Services receiving these requests can see network information such as your connection's public IP address, the resources requested, and request times, and the sea areas you browse or select, those your route crosses, or the one you are roughly in, may be inferred from the resources requested; DingHai does not add your coordinates to these requests and does not attach DingHai account sign-in credentials or anchor-watch records.

After you add an onboard data source, DingHai connects to the Signal K or NMEA 0183 address you enter, or receives gateway broadcasts on this device; when you open "Data Sources", DingHai also looks for data sources on the local network that you can add. When connecting, DingHai uses the Signal K username and password you enter, or the token obtained by requesting access, to authenticate with the Signal K service you configured; they are not routed through DingHai servers. DingHai does not send your anchor-watch records, tracks, or DingHai account information to onboard data sources.

## 4. Who can see this data

- <strong>Your other devices:</strong> Other devices on the same account with sync on receive anchor-watch records while the app is in the foreground, to view an anchor watch in progress and keep a copy of the record; after an anchor watch ends, those devices can also change the record name and photo or delete the record. The sync service provides the account data it receives as described in Section 3 only to devices signed in to that account.
- <strong>The developer:</strong> Anchor-watch records and their photos are stored on Cloudflare services used by DingHai. When troubleshooting, the developer can view an account's anchor-watch records, position fixes, and photos. Developers with access to the Cloudflare storage can also view the account sync data stored there.
- <strong>Apple and Cloudflare:</strong> provide the system services and infrastructure services described in Section 3, respectively.
- <strong>Data sources and onboard data sources:</strong> Data sources and the services to which they redirect receive the network request information described in Section 3; Signal K servers you add receive connection requests and any login credentials you enter for those servers; when you request access, they also receive the app name and a randomly generated identifier.
- <strong>Nearby DingHai devices:</strong> When Onboard Call is on, other DingHai devices on the same network can see this device's station name; if you set a boat passcode, only devices on the same network or nearby that use the same passcode can. The devices you call receive your voice messages (see Section 6).

DingHai processes the data described above only to provide local anchor watch, route guidance, underway watch, man-overboard alarms, track recording, maps and charts, tides, weather and navigational warnings, onboard data connections, Onboard Call, accounts, anchor-watch record sync, the account data sync described in Section 3, cross-device viewing and alert notifications, security, and support. DingHai does not sell personal data or share it with advertising, analytics, or data-broker services; it includes no advertising SDKs or third-party analytics SDKs; and anchor-watch data is not used for advertising, profiling, or cross-app tracking.

This website uses no cookies, analytics, tracking pixels, or third-party fonts.

## 5. Cross-device alerts

When you're signed in with sync on, DingHai servers use the uploaded positions and, on finding that an anchor watch in progress has gone outside the alarm radius or that no position has been received for some time, may send alerts through APNs to other devices on the same account that are registered for push. The alert title contains the name of the device that started the watch, and the record name when there is one. For this purpose the servers store those devices' push tokens.

Notifications are a supplementary feature and may be delayed or lost; DingHai does not guarantee delivery, and they must not replace the local alarm on the device aboard.

## 6. What you control

### Permissions

- <strong>Location while using the app:</strong> shows the vessel position, places the anchor, calculates distance, guides you along a route, runs an underway watch, handles a man-overboard alarm, or records a track you explicitly start. Once started, guidance, an underway watch, a man-overboard alarm, or track recording continues while locked or in another app.
- <strong>Always and precise location:</strong> continues anchor watch while locked, in another app, or when iOS wakes the app for a location condition.
- <strong>Notifications:</strong> alerts you when an anchor-drag risk is detected on this device; after you sign in with sync on, also shows alerts about anchor watches on the account's other devices (see Section 5).
- <strong>Local Network:</strong> finds Signal K data sources and gateways broadcasting NMEA 0183, and receives onboard data from the Signal K, NMEA 0183 TCP or UDP sources you add; when Onboard Call is on, also finds and connects to other DingHai devices on the same network, and, if you set a boat passcode, to nearby devices that use the same passcode.
- <strong>Microphone:</strong> used only while you record an Onboard Call voice message. Calls and messages go directly to the device or all devices you call, not through DingHai's servers. Without a boat passcode, DingHai devices on the same network can call each other without pairing, and calls and messages are not encrypted, so use this only on a network you trust. With a 4-digit boat passcode, only DingHai devices on the same network or nearby that use the same passcode can call each other, and calls and messages are encrypted with that passcode. A 4-digit passcode is easy to guess: it keeps other boats from connecting by mistake, but does not make calls private. Each sending or receiving device keeps only its most recent messages.

DingHai does not request camera or contacts access. Only photos you explicitly choose through the system photo picker are added to anchor-watch records; photos are saved again as JPEG within a size limit, without copying location or other metadata from the originals.

You can revoke location, notification, or microphone access in Settings. Revoking a permission required for anchor watch will stop the corresponding protection.

### The sync switch

You can turn off "Sync Anchor-Watch Records" on the app's account screen. When it is off, this device stops uploading and downloading anchor-watch records, including the wind, pressure, and forecasts saved with them, and asks the server to delete its push token. No records are deleted; anything not yet uploaded stays on this device and is uploaded after you turn sync back on, and anchor watch on this device continues as usual. Records already on the servers and sync among the account's other devices are unaffected. After it is off, this device may still receive alerts already sent or sent before its push token is deleted; if it is running an anchor watch, other devices on the same account may receive a position-lost alert about it.

### Deleting records

Only ended anchor-watch records can be deleted individually in the app. When you delete a synchronized record, the server deletes that record's contents, position fixes, photos, wind, pressure, and forecasts and keeps only a deletion marker with no anchor-watch content, so that the account's other devices delete their copies. A deletion made while sync is off is submitted to the server only once this device resumes sync for the same account; if you sign out before it is submitted, the deletion does not reach the server.

You can delete ended tracks individually in the app; a track that has not ended on another device cannot yet be deleted on this one. You can also delete individual recent searches or clear them all on the search screen.

### Signing out

You can sign out from the app's account screen. When you sign out, the server revokes this device's sign-in and deletes its push token; the app then removes the anchor-watch records and photos belonging to that account from this device, including records not yet fully uploaded, except an anchor watch in progress on this device. Tracks synced from other devices are also removed; tracks recorded or imported on this device remain. The account's marks, route plans, and tracked-vessel positions and particulars stay stored on this device but are no longer shown. Your vessel details and units stay on this device and remain in use. The records on DingHai servers are unaffected and synchronize again when you sign back in.

### Deleting the account

You can delete the DingHai account from the app's account screen. When you delete the account, DingHai servers delete the account's anchor-watch records (including any anchor watch in progress), position fixes, and photos, delete the account, Apple identity link, devices, sign-in sessions, and push tokens, and ask Apple to revoke authorization. The app then removes from this device the anchor-watch records and photos belonging to that account (except an anchor watch in progress on this device), tracks synced from other devices, and the account's marks, route plans, and tracked-vessel positions and particulars, and clears the DingHai sign-in credentials from the Keychain; tracks recorded or imported on this device remain, as do your vessel details and units. Those of the tracks that have ended will be assigned to the next account that signs in on this device and uploaded. The account's other devices follow the sign-out steps the next time they connect and find that the sign-in has ended.

Once you are signed in with sync on, anchor-watch records on this device that are not yet assigned to any account are assigned to the current account; anchor-watch records on this device that are not assigned to any account are unaffected by signing out or deleting the account.

### Deleting the app

Deleting the app removes data stored within the app, including anchor-watch records not yet uploaded; it does not delete anchor-watch records, tracks, or other data already uploaded to DingHai servers, and after reinstallation, they synchronize to the device again once you sign in to the same account (anchor-watch records also need sync on). To remove them from the servers, delete them individually or delete the account. Voice messages on other devices remain.

## 7. Diagnostic reports

To investigate crashes, hangs, and overheating, DingHai first saves system-generated diagnostic reports (crash causes, where hangs occur, power usage and performance statistics, and the system version and device model) on this device, then attempts to send them automatically to DingHai's servers, along with the app version number, build number, and app identifier. DingHai does not attach account information, boat positions, or device identifiers to the reports, does not link them to your identity, and does not use them for tracking. Each time the server receives a new report, it deletes reports stored for more than 90 days.

## 8. Intended use

DingHai is an anchor-watch aid. It does not provide emergency rescue or vessel control and cannot replace
safe anchoring procedures, a human watch, or compliant marine equipment. Always maintain independent safety measures.

## 9. Updates and contact

If our data practices materially change, we will update this policy, this effective date, and the App Store Privacy Nutrition Label together, and provide an in-app notice when appropriate.

For privacy questions, contact the development team through
[GitHub Issues](https://github.com/jkqq147-team/dinghai-legal/issues).
Do not include vessel positions, tracks, or other sensitive information in a public issue.
