# GridFix privacy policy for iPhone, iPad and Apple Watch

**Using MGRS GPS for Android?** [Jump to the existing Android version](#android). The Apple section applies only to GridFix on iPhone, iPad and Apple Watch.

Apollo Developments LLC operates GridFix. Effective for iOS on December 13, 2026. Write to [support@apollodevstudio.com](mailto:support@apollodevstudio.com) about this policy or your data.

This policy covers GridFix on iPhone, iPad and Apple Watch. You can read your grid and use the compass without creating a team account. Connecting to a team, using online maps, buying hosting and sending feedback each involve different information. GridFix does not sell personal information or use it for targeted advertising.

[How to delete a team, leave a team or request data removal](#deletion-and-privacy-requests)

## Your device and watch

Your personal library, tracks, waypoint photos, settings and downloaded maps are stored on your device. You control exports and backups. Your device or computer backup service can keep copies. Deleting an item in GridFix does not delete copies you exported or sent to others.

With location permission, GridFix uses your position to show your grid, measure distances, follow routes and record tracks. Navigation, recording, alerts and team position sharing can continue while the screen is locked. Stop the active feature or revoke location permission in device settings to stop location use. Revoking access affects navigation.

A paired watch can receive your selected waypoint, map features, settings, team updates, guidance and offline data. It can keep a local copy between sessions. A watch can use its own GPS for position. Check both devices when removing saved information.

## Maps, elevation and roads

Online providers receive your network address and can infer an area from the map tiles, elevation tiles or regions requested. A map that follows your position can reveal where you are. GridFix may check a download size before you start a download.

Phone and tablet layers use USGS and, where available, Esri. Apple Watch uses Apple Maps online and can receive USGS data downloaded by iPhone. Elevation data comes from AWS Terrain Tiles. Regional road files use OpenStreetMap data from Geofabrik. For the Gulf region and Iraq, GridFix requests regional road files from Apollo’s server. The request tells Apollo which area you selected. Working with downloaded data locally does not require a fresh download.

## Team connections

You choose your TAK server. The operator can be your organization, another provider or GridFix. When you connect, the server sees that you are online. Even with **Share my position** off, it receives your callsign (the name you use on the team), team and role labels, an app-generated identifier, app version and platform. The server also receives your sign-in information and network address.

**Share my position** sends your position and accuracy to the team. Turn it off to stop sharing your position while staying connected. Hiding the team layer only changes what you see. Disconnect to stop live team communication.

Messages and shared map items go through the selected server. Files you choose to share can include photos, voice recordings, music, other audio, videos and documents. These files can identify you or other people. Other people can keep what you send. A team seat without Pro provides limited access to the team's shared data. Ending the seat removes the seat-only map layer. Previously received messages or files can remain on devices.

GridFix remembers on this device which version of the team rules you accepted. It checks outgoing chat text and file captions on the device for a short list of English racial slurs. If a new draft is flagged, you can edit it before sending. This check does not scan files or images, send text to a moderation service or make a report.

Blocking a sender stores their identifier and callsign in your local chat history. This stops new messages from that sender for that team account on that device. Earlier messages and location sharing are unchanged.

If you choose to report a message, GridFix can open an email draft with the message time and a message ID when available. It leaves out the chat text, attachments and sender’s name. If you send the email, we receive your email address, the report details and anything you add. We use these to review the report and respond.

Ask the operator of a third-party server how it protects, retains and deletes your data.

## GridFix Standard hosting

GridFix uses Amazon Web Services (AWS). You can choose Oregon in the United States or Sydney in Australia for your team server. Our ordering service runs in Northern Virginia, United States. It processes your order and stores team backups there, even if you choose Sydney. Backups can include messages, shared positions, map items and files. We use Google Workspace for support email and have not selected a storage region. Your team region does not determine where email is stored or processed. Our email provider and its subcontractors may process support messages in countries where they operate, subject to applicable data location commitments. Our email and hosting providers also keep their own service records. How long they keep those records depends on the type of information, why they need it and their legal obligations.

The Standard server processes team content in readable form. Operators with appropriate access can read it. Account records include sign-in times and the last sign-in IP address. Shared folders retain their contents and contributor information while the folders exist.

Each night, the team server is scheduled to remove chat messages, positions, map messages and device statistics older than 30 days. Backups and service interruptions can delay cleanup. Some positions and map messages can remain longer while a newer chat message or a video stream still refers to them. Anyone on the team can read messages sent to All Chat Rooms, including people who join later while those messages are still available.

A shared file becomes eligible for removal 30 days after upload. If a shared folder still lists it, the server keeps it until the last folder reference is removed and the file is over 30 days old. The next successful cleanup removes the file and its record of who uploaded it and who could read it. The server keeps a digital fingerprint of the file and its upload and expiry times. After the file has been expired for 365 days, this record is eligible for removal during nightly cleanup. People who downloaded a copy can still keep it.

Backups can retain items removed from the live database. Each team server is scheduled to make a nightly backup. It normally keeps up to seven recent backups locally. After a successful backup, it checks for local archives at least 15 days old and removes them. Separate recovery copies can last longer.

For active Standard servers, GridFix normally tries to refresh the recovery copy in Virginia every six hours. The copy can use a recent backup. It can be older if a transfer or backup fails. After the grace period, GridFix attempts a final backup. A backup can omit files if it reaches the storage limit. Keep independent copies of important files.

Standard team servers aim to keep technical logs for about 30 days. Storage limits can shorten that period. Rotation or cleanup can run later. The ordering service also logs the time, request method, path, result and some errors. A path can contain an order or team identifier. In Virginia, the system journal keeps these records according to storage limits, with no fixed deletion date. The server also sends logs to a separate local file. It normally keeps the current file and four weekly archives. Backups can keep older copies.

## Payment, delivery and recovery

Apple handles App Store purchases. Your store account manages your GridFix Pro subscription. GridFix checks your access with the store. We do not receive your payment card details. For hosted orders, GridFix verifies purchase proof and records the transaction, product, platform, installation identifier, server settings, management credentials, dates and any delivery failures or refunds. The installation identifier can survive reinstall on Apple devices. We use this information to deliver purchases, avoid applying them twice and resolve problems.

We encrypt the initial sign-in details while they wait for delivery. We clear the delivery copy when the app confirms receipt. Without confirmation, we may keep it longer while we check whether you can access your server. For Standard hosting, we also keep a hash of the recovery code. Keep the code private. Never send it to support.

When paid time ends normally, you have three days to extend the running server. If a final backup succeeds, you can buy time and restore from it before the deadline shown in GridFix. The normal window is 30 days from paid expiry, including those three days.

## Feedback and diagnostics

You decide whether to send feedback. A report can include your text, category, app and system versions and device model. A screenshot is optional and may reveal a location. Every route rating includes route statistics, app and system versions and device model. You can add a score or comment. Coordinates are off by default. If you include them, iPhone and iPad share the saved route points or planned road path. These coordinates can reveal sensitive places. The duration reflects your navigation session. We use ratings, comments, route statistics and any route points you choose to share to evaluate navigation quality and identify improvements. Ratings may wait on your device until you reconnect. Check attachments before sending.

**Crash and freeze reports are optional.** We use them to find and fix problems. They can include the app version, operating system, device model, error codes, parts of the call stack, the screen you were using, available memory and how long the app had been running. They can also indicate whether you were connected to a team, following a route or recording a track.

On iPhone and iPad, open **Settings** in GridFix and choose **Crash reports**. GridFix skips freezes shorter than two seconds.

With **Ask each time**, reports wait on your device. GridFix asks at most once each time you open the app. You can review the reports before deciding. One answer covers all waiting crash and freeze reports.

**Always send** sends waiting reports and future ones automatically. **Never** clears unsent crash and freeze reports and stops new ones. Changing this setting does not recall reports we already received.

Each crash or freeze report from an iPhone or iPad gets its own random ID. The report excludes your name, account and installation IDs, GPS coordinates and chat text. We record when we receive it and group similar errors by software version and where the error occurred in the code. We do not match these reports to you, your device, your purchases or your support emails. We do not use them for advertising or tracking.

Your **Crash reports** setting also covers service certificate errors. These reports can include the service hostname, certificate fingerprint and the set of certificates the app expects. We use them to diagnose connection problems. We temporarily use a hash of the source network address to limit excessive requests.

You decide separately whether to send feedback or rate a route. A screenshot, comment or route you include may identify you.

We schedule cleanup after 365 days for feedback and route ratings, 180 days for crash, freeze and certificate reports, 90 days for local operational alerts and 365 days for aggregate service metrics. Backups can keep copies longer. Submitted screenshots and route shapes are encrypted at rest. Deleting a team does not delete separate reports. These cleanup periods apply only to GridFix records. We have not set an automatic deletion period for support email. Messages and attachments can stay in our mailbox after a case closes, until they are deleted. You can ask us to delete your correspondence using the contact below.

We use Google Apps Script to acknowledge some requests to delete a hosted team. It checks the sender, recipient, subject and other delivery details without requesting the message body or attachments. To avoid duplicate replies, it records a digital fingerprint of the email conversation ID and the time of each reply attempt. The next successful cleanup after 48 hours removes this record. Your support email stays in our mailbox as described above. A person reviews the request. An automatic receipt only confirms that your email arrived.

## Deletion and privacy requests

If you own a paid team, open **TAK → Team server** in GridFix and choose **Delete server** on the team’s card. If you cannot use the app or no longer have your recovery code, follow the [deletion instructions](SUPPORT.md#i-want-to-delete-my-hosted-team) to contact us. On a test server, use **End test server**. Wait for GridFix to confirm that deletion has finished. If cleanup is pending, you may need to retry. Confirmed owner deletion is permanent. It removes the active team database, uploads, recovery backups, invitations and recovery material. It does not recall copies delivered to others or erase separate reports, technical logs or accounting records. A minimal team identifier, deletion receipt and credential version remain to recognize repeated requests and reject obsolete credentials. The service has no automatic deletion date for this minimal record.

Separate accounting records can retain the purchase date, marketplace, amount, currency and transaction identifier. We remove the identifier at the first purchase anniversary. We delete the remaining detached accounting record three years after the end of the purchase calendar year. Apple keeps its own records.

If you joined a GridFix team as a member or admin, choose **Leave server** to request removal of your membership. Wait for confirmation before clearing the app. Once you leave, your login and devices lose access. Server cleanup removes unfinished uploads and your private files unless a shared folder lists them. On a Standard team, if another member also uploaded the same file, their copy can remain. Public files and shared folder contents stay with the team. Teammates can keep copies they received. Earlier backups may still contain your data.

When you leave a Standard team, the team server and our ordering service use identifiers for your team, membership and request to track whether you’ve left. We keep the membership identifier and the outcome with the team’s backup history to help prevent an older backup from restoring your access. This record can stay with a restored team. If we can’t confirm the outcome, we may have to delay a restore.

When you use **Leave server** and GridFix confirms you’ve left a Standard team, the server removes messages linked to that membership from its chat history. If an owner or admin removes your access, your messages can remain.

On a Standard team, an offline teammate may still receive a direct or group message you sent before leaving. The server sets each queued message to expire one hour after it enters the queue.

Older messages without a membership link may remain. New members can see any remaining posts in **All Chat Rooms**. Teammates may keep copies already delivered.

Older shared items and their change history may still show your sign-in name or callsign. Removing a name from a shared item does not remove the item or edits by teammates.

You can ask us to remove content after you leave. Email [support@apollodevstudio.com](mailto:support@apollodevstudio.com) with the type of content and its approximate date. Leave out private team messages, files, passwords and recovery codes. We may need more information to identify your contribution.

**Forget server** removes one saved connection from your device. **Erase TAK data on this device** clears saved TAK connections, credentials and caches for every server on that device. Neither action requests removal of a membership or deletes the hosted team. Leaving or deleting a team does not cancel Pro. Manage your subscription with Apple.

Contact [support@apollodevstudio.com](mailto:support@apollodevstudio.com) to ask about access, correction or deletion. Include only what is necessary to identify the request. We may need to verify your authority. Please contact us if you believe a child has sent us personal information. GridFix is not directed to children.

We will publish changes here with a revised effective date.

---

## Android

The following document applies only to the existing MGRS GPS app on Google Play. Its statements about accounts, servers and billing apply to that Android version alone.

# MGRS GPS Privacy Policy

**Effective date:** September 6, 2026

<!-- Covers MGRS GPS 0.9.30 and later. -->

MGRS GPS ("the app," formerly GridFix) is an MGRS land-navigation and map-plotting app for Android, published by an independent developer ("we", "us"). This policy explains what information the app handles and what leaves your device. The short version: **your data stays on your phone. We run no servers, require no account, and collect nothing.**

## Information the app does NOT collect

The app has no user accounts, no analytics, no advertising, no crash-reporting service, and no servers of our own. We do not collect, store, transmit, sell, or share:

- your location or location history,
- your waypoints, routes, tracks, drawings, or unit plots,
- your name, email address, contacts, photos, or files,
- device identifiers or usage statistics.

## Location

The app uses your device's GPS/GNSS receiver to show your position, navigate to waypoints, record tracks, and run practice courses. All position processing happens **on your device**. Your location is never sent to us — we have no servers to send it to. Track recordings and marked positions are stored only in the app's private storage on your phone, under your control.

Two features keep using your location after you lock the screen or switch apps, because they cannot work otherwise: **recording a track** and the **pocket guide** (haptic guidance towards a waypoint). While either is running, Android shows a persistent notification with a Stop button; location use ends when you stop the recording or the guide, from that notification or from inside the app. Every position stays on your device throughout.

Location permission is optional for browsing maps; navigation features require it. You can revoke it at any time in Android settings.

## Network use (map data)

To display maps and terrain, the app downloads map tiles and elevation data directly from third-party public map services, The app requests map, imagery and elevation tiles from third-party services (currently Esri's ArcGIS Location Platform, the U.S. Geological Survey's National Map, and the AWS Terrain Tiles open dataset). Those services are operated by others, under their own terms and privacy policies, and may change, rate-limit or withdraw access at any time. Attribution and licence notices for map data, fonts and libraries are shown in the app under Settings → About. We are not responsible for the accuracy, availability or content of third-party data.

Esri basemaps are provided under the ArcGIS Location Platform Agreement (https://www.esri.com/en-us/legal/terms/location-platform). By using those basemaps in the app you agree to comply with the end-user terms of that agreement: basemap tiles may be viewed only inside the app, may be cached on your device only as the service's caching headers permit, and may not be extracted, redistributed, bulk-downloaded or used to build another product or dataset. The app's "Download visible area" feature is limited to public-domain USGS layers for this reason.. When the app fetches a tile, that service receives a standard web request — your IP address and which map tile was requested — governed by that service's own privacy policy. This is the same information any map website receives when you use it. Downloaded tiles and elevation data are cached on your device so previously viewed areas work offline. Maps you import yourself (MBTiles files) involve no network use at all.

## If the app crashes

If the app closes unexpectedly, it saves a technical report — the error, the app version, your device model and Android version — to its private storage on your phone, and asks you the next time you open it whether you want to send it. **Nothing is sent unless you tap Send**, and sending it opens your own email app so you can see exactly what is going and add what you were doing at the time. If you tap Discard, the report is deleted. We run no crash-reporting service.

Separately, Google may report crashes to us through Google Play's own diagnostics if you have turned on sharing usage and diagnostics data in your Android settings. That is a Google feature, not ours, and you control it in your device settings.

## Files you create and share

Backups, GPX/KML/KMZ exports, ATAK data packages, QR codes, and PDF route cards are created on your device and go only where you choose to send them (your own storage, or apps you explicitly share them with). We never see them.

## Purchases

If you subscribe to the app, the purchase is processed entirely by Google Play Billing. We receive no payment card details. Google's handling of your payment information is governed by Google's privacy policy.

## Children

The app is a navigation and training tool and is not directed at children under 13.

## Changes

If a future version of the app changes what data is handled (for example, an optional online feature), this policy will be updated here before that version ships, with a new effective date.

## Contact

Questions about this policy: **ozwash1776@gmail.com**

---
*MGRS GPS is a training and recreation aid, not a primary means of navigation. Verify positions against your issued equipment and current maps.*
