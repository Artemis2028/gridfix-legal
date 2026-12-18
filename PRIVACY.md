# GridFix privacy policy

**Still using MGRS GPS for Android?** [Read the original MGRS GPS policy](#android). For versions 0.9.32 and 1.0.4, the billing notice below also applies. It clarifies what Google can receive even if you never buy anything. The rest of the GridFix policy covers Android 2.0, Wear OS, iPhone, iPad and Apple Watch.

**Google Play billing checks on Android.** On phones and tablets, MGRS GPS (versions 0.9.32 and 1.0.4) and GridFix 2.0 automatically check your purchase status with Google Play when you open or return to the app. Google’s billing library can send Google technical information about successful or failed requests and connection problems. Google uses this information to improve billing and troubleshoot errors. Your GridFix crash report setting only controls the reports you send to Apollo. In MGRS GPS, you choose whether to email a crash report. Neither choice turns off billing checks. [Google’s privacy policy](https://policies.google.com/privacy) explains how Google handles this information.

Apollo Developments LLC operates GridFix. First effective for iOS on December 13, 2026. iOS policy updated December 15, 2026. Effective for Android 2.0 and Wear OS on December 16, 2026. Android billing clarification dated December 18, 2026. Write to [support@apollodevstudio.com](mailto:support@apollodevstudio.com) about this policy or your data.

You can read your grid and use the compass without creating a team account. Connecting to a team, using online maps, buying hosting and sending feedback each involve different information. GridFix does not sell personal information or use it for targeted advertising.

[How to delete a team, leave a team or request data removal](#deletion-and-privacy-requests) · [Request deletion from GridFix without the app](https://api.apollodevstudio.com/account-deletion/)

**How to withdraw consent**

You can change your choices at any time. On iPhone or iPad, choose **Offline only** in Map layers to stop new online map requests. On Android, turn off **Online maps** in Map layers. On Wear OS, open **Map → Info** and choose **Use offline maps**. Turn off automatic road file size checks separately in **Settings → Road snapping**. To stop sharing your position with your team, turn off **Share my position**. To stop sending crash and freeze reports, choose **Never** in **Settings → Crash reports**. These choices affect future requests. They do not erase data already sent. You can [ask us to remove your data](#deletion-and-privacy-requests).

## Who receives your information

Third parties with whom Apollo shares your data, including service providers, will protect it at least as well as this policy and Apple’s App Review Guidelines require.

We use Amazon Web Services (AWS) to run GridFix hosting, process orders, store backups and receive reports. The [AWS Customer Agreement](https://aws.amazon.com/agreement/) limits how AWS can access, use and disclose the content we host. We use [Google Workspace](https://cloud.google.com/terms/data-processing-addendum/) for support email. If you contact us, we use your address and the details you send to respond. The sections below explain what online map and download providers receive, how Apple and Google handle purchases and what happens when you connect to a team.

[GitHub](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement) hosts our privacy policy, terms and help pages. When you open a page, GitHub receives your network address and the page request. Apple Watch requests this policy from GitHub when you open it. Wear OS saves a copy for offline reading. After 24 hours it tries to refresh that copy the next time you open it. If the update fails, you may still see the earlier version. GitHub may use network addresses to estimate a general location.

## Your device and watch

Your personal library, tracks, waypoint photos, settings and downloaded maps are stored on your device. You control exports and backups. Your device or computer backup service can keep copies. Deleting an item in GridFix does not delete copies you exported or sent to others.

With location permission, GridFix uses your position to show your grid, measure distances, follow routes and record tracks. Navigation, recording, alerts and team position sharing can continue while the screen is locked. Stop the active feature or revoke location permission in device settings to stop location use. Revoking access affects navigation.

A paired watch can receive your selected waypoint, map features, settings, team updates, guidance and offline data. It can keep a local copy between sessions. A watch can use its own GPS for position. Check both devices when removing saved information.

On Android, your phone can tell your paired Wear OS watch whether you have Pro, even when you use the free version. With Pro, the phone can also sync the map and team information described above. Clearing the selected waypoint on your phone changes the target on the watch after it syncs. It doesn’t delete the waypoint from your library. [Google’s Wear OS service](https://developer.android.com/training/wearables/data/overview) can carry these updates over Bluetooth or through Google’s servers, depending on the connection.

## Maps, elevation and roads

Online providers receive your network address and can infer an area from the map tiles, elevation tiles or regions requested. A map that follows your position can reveal where you are. Choose online or saved maps when you start GridFix. To stop automatic map and elevation requests, use Map layers on your phone or tablet. Wear OS has a separate choice in Map → Info. Requested downloads and updates can still contact providers.

On phones and tablets, maps come from the [U.S. Geological Survey](https://www.usgs.gov/office-of-the-director/privacy-policies) and, where available, [Esri](https://www.esri.com/en-us/privacy/overview). For elevation, GridFix requests a map square directly from [Mapzen Terrain Tiles on AWS](https://registry.opendata.aws/terrain-tiles/). The service sees your IP address, the square and its zoom level. Apple Watch uses [Apple Maps](https://www.apple.com/legal/privacy/data/en/apple-maps/) online and can receive USGS data downloaded by iPhone. Wear OS uses USGS or Esri for online maps.

A requested map square may be somewhere you are browsing or your current location. As you move, several requests together may reveal your route. Choose offline maps on your device to use saved areas without requesting new tiles.

**How providers handle these requests**

[USGS](https://www.usgs.gov/office-of-the-director/privacy-policies) says it logs IP addresses and requested resources for internal site management, including performance monitoring. [Esri](https://www.esri.com/en-us/privacy/privacy-statements/privacy-supplement) treats customer data as confidential under its service terms. These notices do not specify a deletion date for each map request.

GridFix uses elevation tiles for contour lines, terrain visibility estimates and saved offline terrain. [Mapzen, a Linux Foundation project](https://registry.opendata.aws/terrain-tiles/), manages the public terrain dataset on AWS. GridFix requests tiles directly from that service. The request identifies the square and its zoom level. It does not include your saved route file, chat messages or purchase details.

The [Linux Foundation](https://www.linuxfoundation.org/legal/privacy-policy) describes how it protects personal information and generally keeps it for as long as needed for the purpose of collection. It may keep records longer for legal obligations or disputes. The terrain service may log your IP address together with the map square, zoom level and time. The public notices do not say whether it keeps these details together or for how long. Deleting a saved map removes the local copy. It does not delete a provider’s request logs.

GridFix can suggest road regions on your device. Automatic file size checks are off by default. On iPhone and iPad you can enable estimates at first use. On any phone or tablet, turn on **Check road file sizes automatically** under **Settings → Road snapping**. GridFix can then check regions suggested by your map, route or search, even with offline maps. When you pause while typing, GridFix can check up to eight matching regions before you pick one. Your search text stays on your device. The regional filenames can suggest what you searched for. Turn the switch off to stop future automatic estimates. Downloads, updates and requests for missing road coverage can still check file sizes as part of getting the files.

Road data comes from OpenStreetMap. GridFix can contact [Geofabrik](https://www.geofabrik.de/geofabrik/imprint.html) for a list of regions. For most regions, size checks and downloads send your network address and the regional filename to Geofabrik. Geofabrik says it keeps individual download records, including part of your IP address and the requested URL, for 90 days and summary statistics longer. Apollo receives the requests for Gulf and Iraq files. You can use saved data locally without downloading it again.

## QR scanning on Android

On Android, GridFix starts Google’s scanner only when you choose **Scan QR**. Typing a code or pasting a link skips the scanner. Google Play services processes the camera image on your device. GridFix receives the scanned text. Google says its scanner does not send the image or the result to Google. If you use the result to join a team, GridFix contacts the selected server. You can also paste a link or enter a code where offered.

[Google’s ML Kit](https://developers.google.com/ml-kit/terms) sends Google technical data about scanner use and performance. This can include device and app details, installation identifiers, scanner settings and response times. Google uses these records to diagnose problems, maintain and improve the scanner and detect misuse. GridFix’s **Crash reports** setting does not control these records.

## Team connections

You choose your TAK server. The operator can be your organization, another provider or GridFix. When you connect, the server sees that you are online. Even with **Share my position** off, it receives your callsign (the name you use on the team), team and role labels, an app-generated identifier, the platform and a version label. The server also receives your sign-in information and network address.

On Android, GridFix creates a random TAK identifier for this installation. It can send the same identifier to different team servers. Operators who compare records could recognize the same installation even if you change your callsign. The version label in the team’s online status can differ from the version you installed.

If you import a team connection on Android, check who runs the server before you join. An independent operator decides how long to keep team records and who can access them. Ask that operator to remove records on its server. You can [contact Apollo separately](#deletion-and-privacy-requests) about information we hold.

On Android, GridFix declines imported team connections that are unencrypted. If you saved one in an earlier version, it stays listed so you can replace it or forget it. GridFix won’t reconnect to it. Ask your team administrator for an encrypted package.

**Share my position** sends your position and accuracy to the team through the server you choose. On an Android phone or tablet, this can include an approximate location. While sharing is on, outgoing chat messages can also include your position. For live team sharing on Android, GridFix sends a position only if it is no more than 30 seconds old and the device reports an accuracy of 1 km or better. Turn it off to stop sharing your position while staying connected. Hiding the team layer only changes what you see. Disconnect to stop live team communication.

On iPhone and iPad, team position sharing requires Precise Location. While sharing is on, a chat message can also include your position. If you turn off Precise Location, GridFix pauses position sharing and you can still chat. If you turn Precise Location back on, sharing can resume with a fresh position. To keep it off, turn off **Share my position** in GridFix.

Messages and shared map items go through the selected server. Files you choose to share can include photos, voice recordings, music, other audio, videos and documents. These files can identify you or other people. Other people can keep what you send. A team seat without Pro provides limited access to the team's shared data. Ending the seat removes the seat-only map layer. Previously received messages or files can remain on devices.

On Android, a queued chat message can go out when you reconnect. If **Share my position** is on when GridFix sends the message, it can include your location at that time.

When you share a waypoint or drawing in Android chat, GridFix uses the version saved when it sends the item. If a recipient requests a missing item later, GridFix can automatically send them the latest version, including edits you made after sharing it. For private changes, create a separate item in an unshared folder.

On Android, a folder you share live can send visible map items to everyone on the selected server. New items and edits can go out automatically, including after you reconnect. In a collaborative folder, other members can see and edit shared items. GridFix can queue changes while you’re offline and send them when you reconnect. Check which folder you’re saving to before adding a private waypoint or drawing.

Direct and group messages include participant IDs that can show who talks to whom. When you share a file in All Chat Rooms, GridFix can also send the server individual IDs of teammates who are online. The server can keep a record of who shared the file and who can download it. GridFix uses the team roster and does not read your device’s address book.

Your team server can see who exchanges direct messages. GridFix automatically confirms delivery to the sender, even before you open the message. On Android, delivery receipts can go out while the team rules pause outgoing messages. By default, GridFix also tells the sender when you read a message. To choose when to send read receipts, turn on **Confirm chat reads by hand** under **TAK → Server** on Android or under Settings → TAK server on iPhone and iPad. Use **Mark as read** when you’re ready. Delivery receipts stay on. This setting does not change position sharing.

GridFix remembers on this device which version of the team rules you accepted. It checks outgoing chat text and file captions on the device for a short list of English racial slurs. If a new draft is flagged, you can edit it before sending. This check does not scan files or images, send text to a moderation service or make a report.

Blocking a sender stores their identifier and callsign in your local chat history. In a temporary Android chat, the block lasts only for that session. This stops new messages from that sender for that team account on that device. Earlier messages and location sharing are unchanged.

On Android, you can prepare a report about a message, sender or numbered attachment. If you tap **Send report**, GridFix tries to submit it directly to Apollo. You choose a reason, check the team host and review the report before sending. GridFix sends the report reference, app platform, host choice, chat type, reason, what you’re reporting, message time and the message ID when available. This can help us locate the original message. The report leaves out names, team and chat names, message text, filenames, files, location and your contact details. We can’t reply to you through an in-app report.

Our ordering service in Northern Virginia sends these details to Apollo’s support mailbox through Amazon Simple Email Service. We use them to review reported behavior. The service keeps a receipt with the random report reference, a digital fingerprint, submission time and acceptance status to avoid duplicates. We schedule receipt cleanup after 48 hours. The support email is kept separately under the email retention terms below. If you want to ask about a report or request deletion, email support with its reference.

If you choose to report a message, GridFix can open an email draft with the message time and a message ID when available. It leaves out the chat text, attachments and sender’s name. If you send the email, we receive your email address, the report details and anything you add. We use these to review the report and respond.

Before you connect to a server run by another organization, check who operates it and how it uses, keeps and deletes your information. Contact that operator for help removing data on its server. For GridFix hosting, contact [support@apollodevstudio.com](mailto:support@apollodevstudio.com).

## GridFix Standard hosting

GridFix uses Amazon Web Services (AWS). You can choose Oregon in the United States or Sydney in Australia for your team server. Our ordering service runs in Northern Virginia, United States. It processes your order and stores team backups there, even if you choose Sydney. Backups can include messages, shared positions, map items and files. We use Google Workspace for support email and have not selected a storage region. Your team region does not determine where email is stored or processed. Our email provider and its subcontractors may process support messages in countries where they operate, subject to applicable data location commitments. Our email and hosting providers also keep their own service records. How long they keep those records depends on the type of information, why they need it and their legal obligations.

The Standard server processes team content in readable form. Operators with appropriate access can read it. Account records include sign-in times and the last sign-in IP address. Shared folders can keep map items and edits while the folders exist. Files in those folders are also subject to the removal rules below.

Each night, the team server is scheduled to remove chat messages, positions, map messages and device statistics older than 30 days. Backups and service interruptions can delay cleanup. Some positions and map messages can remain longer while a newer chat message or a video stream still refers to them. Anyone on the team can read messages sent to All Chat Rooms, including people who join later while those messages are still available.

A shared file normally becomes eligible for cleanup 30 days after upload. If a shared folder lists the file, routine cleanup waits until the file is over 30 days old and no folder lists it. Leaving the team can remove a file earlier. When a file expires, the server removes access to it. If it cannot remove the stored copy immediately, cleanup can take longer.

The server keeps a digital fingerprint of an expired file and its upload and expiry times. This record becomes eligible for nightly cleanup 365 days after expiry. People who downloaded a copy can keep it.

If a moderator decides to remove a team owner’s post and its single hosted attachment, GridFix can keep a record to prevent them from reappearing after a restore. It includes team and message identifiers, the upload time and digital fingerprints of the post and file. This record excludes the message text, filename and reporter’s identity. It can follow a restored team until the last team linked to that backup history is deleted. Support emails are kept separately.

Backups can retain items removed from the live database. Each team server is scheduled to make a nightly backup. It normally keeps up to seven recent backups locally. After a successful backup, it checks for local archives at least 15 days old and removes them. Separate recovery copies can last longer.

For active Standard servers, GridFix normally tries to refresh the recovery copy in Virginia every six hours. The copy can use a recent backup. It can be older if a transfer or backup fails. After the grace period, GridFix attempts a final backup. A backup can omit files if it reaches the storage limit. Keep independent copies of important files.

Standard team servers aim to keep technical logs for about 30 days. Storage limits can shorten that period. Rotation or cleanup can run later. The ordering service also logs the time, request method, path, result and some errors. A path can contain an order or team identifier. In Virginia, the system journal keeps these records according to storage limits, with no fixed deletion date. The server also sends logs to a separate local file. It normally keeps the current file and four weekly archives. Backups can keep older copies.

## Payment, delivery and recovery

On Android, opening **Team server** can start a capacity check before you buy anything. GridFix sends Apollo an identifier for this installation, the selected plan and region, and any preferred region. It also tells us you’re using Google Play. We use this information to check capacity and create a temporary checkout record when service is available. This record does not guarantee a server. Changing the plan or region can repeat this check. Checking availability does not place an order or charge you.

[Apple handles App Store purchases](https://www.apple.com/legal/privacy/data/en/app-store/) and Google handles Google Play purchases. Your store account manages your GridFix Pro subscription. GridFix checks your access with the store. We do not receive your payment card details. For hosted orders, GridFix verifies purchase proof and records the transaction, product, platform, installation identifier, server settings, management credentials, dates and any delivery failures or refunds. The installation identifier can survive reinstall on Apple devices. We use this information to deliver purchases, avoid applying them twice and resolve problems.

When we process a refund for hosting time, we can record the number of seconds removed against the order reference. If Apple reverses a refund, we may keep its decision time and reference with the order to check whether we need to restore service. If you already used all the time, the number of seconds removed can be zero. It has no fixed deletion date after ordinary expiry. We remove it when we erase that server at the owner’s request. Separate accounting records can remain as explained below.

For a seat upgrade, we record which server received it, the end time it covered and whether we delivered or restored the seats. If Apple changes a refund decision, we can also keep the time and reference of its notice with the order. We use these details to check which decision came last and whether you still have the seats you paid for. We remove these details from the order when we erase the server at the owner’s request. Separate purchase and notification records can remain.

We encrypt the initial sign-in details while they wait for delivery. We clear the delivery copy when the app confirms receipt. Without confirmation, we may keep it longer while we check whether you can access your server. For Standard hosting, we also keep a hash of the recovery code. Keep the code private. Never send it to support.

When paid time ends normally, you have three days to extend the running server. If a final backup succeeds, you can buy time and restore from it before the deadline shown in GridFix. The normal window is 30 days from paid expiry, including those three days.

## Feedback and diagnostics

**Google Play reviews.** After you reach a destination or finish a course on Android, Google Play may ask you to rate GridFix. You can dismiss the prompt. If you submit a rating or write a review, it goes to Google Play. Reviews can be public. In a closed test, Google shares the review privately with Apollo. [Google explains how reviews work](https://developer.android.com/guide/playcore/in-app-review).

You decide whether to send feedback. A report can include your text, category, app and system versions and device model. You can send feedback without a screenshot. Check any screenshot before you attach it. It may show your location or other private information. Every route rating includes route statistics, app and system versions and device model. You can add a score or comment. Coordinates are off by default. If you include them, iPhone and iPad share the saved route points or planned road path. Android shares the route checkpoints. These coordinates can reveal sensitive places. The duration reflects your navigation session. Ratings may wait on your device until you reconnect. We use them to evaluate navigation quality and identify improvements. Check attachments before sending.

**Crash and freeze reports are optional.** We use them to find and fix problems. They can include the app version, operating system, device model, error codes, parts of the call stack, the screen you were using, available memory and how long the app had been running. They can also indicate whether you were connected to a team, following a route or recording a track.

On iPhone and iPad, open **Settings** in GridFix and choose **Crash reports**. GridFix skips freezes shorter than two seconds. On an Android phone or tablet, open **Settings** and scroll to **Crash reports**.

With **Ask each time**, reports wait on your device. GridFix asks at most once each time you open the app. You can review the reports before deciding. One answer covers all waiting crash and freeze reports.

**Always send** sends waiting reports and future ones automatically. **Never** clears unsent crash and freeze reports and stops new ones. Changing this setting does not recall reports we already received.

Each crash or freeze report from an iPhone or iPad gets its own random ID. The report excludes your name, account and installation IDs, GPS coordinates and chat text. We record when we receive it and group similar errors by software version and where the error occurred in the code. We do not match these reports to you, your device, your purchases or your support emails. We do not use them for advertising or tracking.

Your **Crash reports** setting also covers service certificate errors. These reports can include the service hostname, certificate fingerprint and the set of certificates the app expects. We use them to diagnose connection problems. We temporarily use a hash of the source network address to limit excessive requests.

You decide separately whether to send feedback or rate a route. A screenshot, comment or route you include may identify you.

We schedule cleanup after 365 days for feedback and route ratings, 180 days for crash, freeze and certificate reports, 90 days for local operational alerts and 365 days for aggregate service metrics. Backups can keep copies longer. Submitted screenshots and route shapes are encrypted at rest. Deleting a team does not delete separate reports. These cleanup periods apply only to GridFix records. We have not set an automatic deletion period for support email. Messages and attachments can stay in our mailbox after a case closes, until they are deleted. You can ask us to delete your correspondence using the contact below.

We use Google Apps Script to check the sender, recipient, subject and other delivery details of potential team deletion requests. Only a new email sent directly to support@apollodevstudio.com with the subject **GridFix hosted server deletion request** can receive an automatic receipt. A receipt confirms delivery. Wait for a person to confirm deletion. The script does not request message bodies or attachments. To avoid duplicate replies, it stores a digital fingerprint of the email conversation ID and the time of each reply attempt. The next successful cleanup after 48 hours removes that record. This does not delete your support email. A person reviews each deletion request. Membership and content requests go to a person without an automatic receipt.

## Deletion and privacy requests

If your team uses a server outside GridFix hosting, contact its operator to remove your login and data from its server. If you’re unsure who hosts the team, ask the person who invited you. You can still [ask Apollo to remove information we hold](https://api.apollodevstudio.com/account-deletion/#content-removal), including feedback or support emails.

If you own a paid team hosted by GridFix, open **TAK → Team server** in GridFix and choose **Delete server** on the team’s card. If you cannot use the app or no longer have your recovery code, [request deletion of a team you own](https://api.apollodevstudio.com/account-deletion/#support) or start a new email directly to [support@apollodevstudio.com](mailto:support@apollodevstudio.com?subject=GridFix%20hosted%20server%20deletion%20request) with the subject **GridFix hosted server deletion request**. Include only your Apple Order ID or Google Play order number. Never send passwords, recovery codes, sign-in links or payment details. A person must verify ownership. An automatic receipt only confirms that your request arrived. On a test server, use **End test server**. Wait for GridFix to confirm that deletion has finished. If cleanup is pending, you may need to retry. Confirmed owner deletion is permanent. It removes the active team database, uploads, recovery backups, invitations and recovery material. It does not recall copies delivered to others or erase separate reports, technical logs or accounting records. A minimal team identifier, deletion receipt and credential version remain to recognize repeated requests and reject obsolete credentials. The service has no automatic deletion date for this minimal record.

Separate accounting records can retain the purchase date, marketplace, amount, currency and transaction identifier. We remove the identifier at the first purchase anniversary. We delete the remaining detached accounting record three years after the end of the purchase calendar year. Apple and Google keep their own records.

If you joined a team hosted by GridFix as a member or admin, choose **Leave server** to request removal of your membership. Wait for confirmation before clearing the app. Once you leave, your login and devices lose access.

If you no longer have the app or can’t use **Leave server** on a GridFix-hosted team, you can [request deletion of your membership and associated data](https://api.apollodevstudio.com/account-deletion/#member) without reinstalling. Email [support@apollodevstudio.com](mailto:support@apollodevstudio.com?subject=GridFix%20membership%20deletion%20request) with the subject **GridFix membership deletion request**. We’ll check that the membership is yours. You don’t need a purchase reference. Never send a password, recovery code or private team content.

On a Standard team, **Leave server** removes unfinished uploads. Once GridFix confirms you’ve left, files the server identifies as uploaded only by you become unavailable, even if you made them public or added them to a shared folder.

If another active member uploaded the same file independently, their copy can remain. For files with current upload records, another person’s private upload alone does not keep your public listing open. A listing someone else also published can stay. Older records may not identify every uploader or publisher. Receiving or downloading a file does not count as uploading it.

The team can keep shared map items and edits. Teammates can keep copies they already received. Earlier backups may still contain your data.

When you leave a Standard team, the team server and our ordering service use identifiers for your team, membership and request to track whether you’ve left. We keep the membership identifier and the outcome with the team’s backup history to help prevent an older backup from restoring your access. This record can stay with a restored team. If we can’t confirm the outcome, we may have to delay a restore.

When you use **Leave server** and GridFix confirms you’ve left a Standard team, the server removes messages linked to that membership from its chat history. If an owner or admin removes your access, your messages can remain.

The Standard server checks newly queued messages linked to your membership before delivery. If you’ve left, it skips those waiting messages. A message already on its way, or an older queued message the server cannot link to your membership, can still arrive. Queued messages are set to expire one hour after entering the queue.

Older messages without a membership link may remain. New members can see any remaining posts in **All Chat Rooms**. Teammates may keep copies already delivered.

Older shared items and their change history may still show your sign-in name or callsign. Removing a name from a shared item does not remove the item or edits by teammates.

You can [ask us to remove specific data](https://api.apollodevstudio.com/account-deletion/#content-removal) while keeping your account, after you leave or after an admin removes you. You don’t need to rejoin or provide an order number. Email [support@apollodevstudio.com](mailto:support@apollodevstudio.com?subject=GridFix%20content%20removal) with the subject **GridFix content removal**. Include the approximate date and the type of item, such as a post, file, feedback report or support email. Leave out private messages, files, passwords and recovery codes. We may need more information to identify your contribution.

**Forget server** removes one saved connection from your device. **Erase TAK data on this device** clears saved TAK connections, credentials and caches for every server on that device. On Android, forgetting one server keeps your callsign and TAK identifier. Erasing all TAK data on the device clears both. Neither action requests removal of a membership or deletes the hosted team. Leaving or deleting a team does not cancel Pro. Manage your subscription with Apple or Google.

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
