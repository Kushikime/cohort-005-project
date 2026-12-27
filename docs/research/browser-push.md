# What browser push needs, and where it fails

Research for [#5](https://github.com/Kushikime/cohort-005-project/issues/5), part of the map in [#3](https://github.com/Kushikime/cohort-005-project/issues/3). Checked 27 December 2026. It gives facts and implications and leaves the decisions in #9, #10 and #11 open.

Labels used below: **Inference** is my reasoning from the cited facts. **Unverified** means I found no primary source, or could not open it.

## Short answer

- Cadence can send push itself. It needs HTTPS, a service worker, one VAPID key pair, a subscriptions table and the `web-push` package. No Google or Apple developer account is needed.
- Push reaches only some Students. On iPhone and iPad it works only after the Student adds Cadence to the Home Screen. On desktop, Chrome must be running; Safari on Mac does not have to be.
- The permission prompt must follow a click. After a "Block", the site cannot ask again.
- Safari on Mac can delete the service worker after 7 days of Safari use without a visit, which is also the point at which a Student becomes idle. Declarative Web Push is WebKit's answer to this.
- A successful send means the push service accepted the message. It does not mean the Student saw it.

## What it needs end to end

| Piece                         | What the sources say                                                                                                                                                                                                                                                                                                               | What it means for Cadence                                                                                                                                                                     |
| ----------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| HTTPS                         | Service workers need HTTPS; browsers treat `localhost` as secure for development ([MDN](https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API/Using_Service_Workers)).                                                                                                                                               | Production needs TLS. Testing on a phone over a LAN address will not work without it (inference).                                                                                             |
| Service worker                | It receives the `push` event and shows the notification ([MDN](https://developer.mozilla.org/en-US/docs/Web/API/Push_API)). Its default scope is the directory it is served from ([MDN](https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API/Using_Service_Workers)).                                               | A static `public/sw.js`, served at `/sw.js`, covers the whole site. It needs no caching or offline support (inference).                                                                       |
| Web app manifest              | Needed on iOS and iPadOS 16.4 to 18 with `display` set to `standalone` or `fullscreen` ([WebKit](https://webkit.org/blog/13878/web-push-for-web-apps-on-ios-and-ipados/)). From iOS 26, any site added to the Home Screen opens as a web app by default ([WebKit](https://webkit.org/blog/17333/webkit-features-in-safari-26-0/)). | Only needed if iPhone and iPad are in scope. It also sets the icon and name.                                                                                                                  |
| VAPID keys                    | A P-256 key pair that identifies the sender. The token must expire within 24 hours and should carry a contact URI ([RFC 8292](https://www.rfc-editor.org/rfc/rfc8292.txt)). Chrome and Edge require the public key when subscribing ([MDN](https://developer.mozilla.org/en-US/docs/Web/API/PushManager/subscribe)).               | Generate once. The private key is a server secret. **Changing the key means every Student has to be subscribed again** ([RFC 8292, section 4.2](https://www.rfc-editor.org/rfc/rfc8292.txt)). |
| Subscription                  | An endpoint URL plus two keys, `p256dh` and `auth`. The endpoint should be kept secret ([MDN](https://developer.mozilla.org/en-US/docs/Web/API/Push_API)).                                                                                                                                                                         | Stored in SQLite; see below.                                                                                                                                                                  |
| Sending library               | [`web-push`](https://github.com/web-push-libs/web-push) encrypts, signs and sends. Version 4.0.0 is ESM and declares Node 16 or later ([package.json](https://raw.githubusercontent.com/web-push-libs/web-push/master/package.json)).                                                                                              | Fits Node 22 and this ESM project. `@types/web-push` on npm is still at 3.6.4, so check the types against 4.0.0.                                                                              |
| Something that triggers sends | Not part of the push standards.                                                                                                                                                                                                                                                                                                    | Same scheduler gap the map already notes.                                                                                                                                                     |

`userVisibleOnly: true` is required by Chrome and Edge ([MDN](https://developer.mozilla.org/en-US/docs/Web/API/PushManager/subscribe)) and by WebKit ([WebKit](https://webkit.org/blog/12945/meet-web-push/)). Every push must therefore show a notification. In Safari, failing to show one gets the subscription revoked ([WebKit](https://webkit.org/blog/16535/meet-declarative-web-push/)). A push cannot be used to check silently whether a Student is still reachable (inference).

## Storing subscriptions

**A subscription belongs to a browser, not a Student.** Each one is unique to a service worker ([MDN](https://developer.mozilla.org/en-US/docs/Web/API/Push_API)). The following are inferences:

- One Student can have several rows, such as a laptop and a phone. Sending to all of them turns one Nudge into several notifications.
- On a shared browser, signing out does not end the subscription. Unless the row is removed or reassigned, the next person sees the previous Student's Nudges.
- A minimal row is: Student, endpoint (unique), `p256dh`, `auth`, expiration time, created, last confirmed and last success or failure.
- The endpoint is a URL supplied by the client that the server later posts to. Accept only `https:` and guard against internal addresses.
- MDN warns that subscription requests must be protected against [CSRF](https://developer.mozilla.org/en-US/docs/Web/API/Push_API). The session cookie is already `SameSite=Lax`.

**Subscriptions end without notice.**

- A push service may expire one at any time, and must then answer sends with `404` ([RFC 8030, section 7.3](https://www.rfc-editor.org/rfc/rfc8030.txt)).
- Apple uses `410` for an expired token ([Apple](https://developer.apple.com/documentation/usernotifications/sending-web-push-notifications-in-web-apps-and-browsers)). Mozilla documents both `404` and `410` ([Autopush](https://mozilla-services.github.io/autopush-rs/http.html)).
- `expirationTime` may be null ([Push API](https://w3c.github.io/push-api/)), so it cannot be the only check.
- Google expires Android registrations after 270 days of inactivity ([Firebase](https://firebase.google.com/docs/cloud-messaging/manage-tokens)). **Unverified** whether the same limit applies to Chrome web push.

**Do not depend on `pushsubscriptionchange`.** [MDN's compatibility data](https://github.com/mdn/browser-compat-data/blob/main/api/ServiceWorkerGlobalScope.json) lists it as missing on iOS, incomplete in Firefox and new in Chrome 138. [Chromium's own feature list](https://chromium.googlesource.com/chromium/src/+/main/third_party/blink/renderer/platform/runtime_enabled_features.json5) still marks a flag of that name as experimental, so the Chrome status is unclear. A sturdier approach is to compare the current subscription with the server on each signed-in visit (inference). That cannot repair a subscription while the Student is away.

## Sending

| Response     | Meaning                                                                                                                                                                                                                                 | Reasonable handling (inference)      |
| ------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------ |
| `201`        | Accepted, **not** delivered ([RFC 8030, section 5](https://www.rfc-editor.org/rfc/rfc8030.txt))                                                                                                                                         | Record as sent, never as seen        |
| `404`, `410` | Subscription gone                                                                                                                                                                                                                       | Delete the row                       |
| `400`, `403` | Bad request or bad VAPID signature ([Apple](https://developer.apple.com/documentation/usernotifications/sending-web-push-notifications-in-web-apps-and-browsers))                                                                       | Our bug: keep the row and alert      |
| `413`        | Too large. 4096 bytes is always allowed ([RFC 8030, section 7.2](https://www.rfc-editor.org/rfc/rfc8030.txt)); some Mozilla bridged connections allow about 2744 ([Autopush](https://mozilla-services.github.io/autopush-rs/http.html)) | Keep payloads short                  |
| `429`, `5xx` | Rate limited or unavailable                                                                                                                                                                                                             | Retry later, honouring `Retry-After` |

Settings that matter for Nudges:

- **TTL**: how long an undelivered message is held. `web-push` defaults to **four weeks** ([README](https://github.com/web-push-libs/web-push#readme)). At 2 a day, an offline Student could come back to a pile of old Nudges, so set it explicitly (inference).
- **Topic**: a new message replaces an undelivered one with the same topic ([RFC 8030, section 5.4](https://www.rfc-editor.org/rfc/rfc8030.txt)). One topic for all Nudges would leave at most one waiting per subscription.
- **Timeout**: `web-push` sets none by default ([README](https://github.com/web-push-libs/web-push#readme)).
- **VAPID contact**: use a real address. Apple may reject `localhost` ones with `403 BadJwtToken` ([README](https://github.com/web-push-libs/web-push#readme)).

## Where it is delivered

| Platform                          | Works?                                                                                                                              | Arrives when the browser is closed?                                                                                                                                                                                                                                                                                                              |
| --------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Chrome, Android                   | Yes                                                                                                                                 | Yes. Android wakes the browser ([web.dev](https://web.dev/articles/push-notifications-faq))                                                                                                                                                                                                                                                      |
| Chrome, desktop                   | Yes                                                                                                                                 | Only if Chrome is still running, even with no windows open. Not if fully quit ([web.dev](https://web.dev/articles/push-notifications-faq))                                                                                                                                                                                                       |
| Edge, Windows                     | Yes                                                                                                                                 | Yes, from Edge 85 on Windows 10 20H1 ([Microsoft, 2020](https://blogs.windows.com/msedgedev/2020/11/16/improving-notifications-badging-microsoft-edge/))                                                                                                                                                                                         |
| Edge, macOS and Linux             | Yes                                                                                                                                 | **Unverified**                                                                                                                                                                                                                                                                                                                                   |
| Firefox, desktop                  | Yes                                                                                                                                 | Firefox must be running ([Mozilla, 2016](https://hacks.mozilla.org/2016/01/web-push-arrives-in-firefox-44/)). Some Windows installs have a companion program that receives push while Firefox is closed ([Mozilla Support](https://support.mozilla.org/en-US/kb/push-notifications-firefox); seen only as a search extract, page would not load) |
| Firefox, Android                  | Yes, from 48 ([MDN data](https://github.com/mdn/browser-compat-data/blob/main/api/PushManager.json))                                | Yes, per web.dev's statement about [any browser on Android](https://web.dev/articles/push-notifications-faq)                                                                                                                                                                                                                                     |
| Safari, macOS                     | Safari 16 on Ventura or later ([WebKit](https://webkit.org/blog/12945/meet-web-push/))                                              | Yes. Safari need not be running ([WebKit](https://webkit.org/blog/12945/meet-web-push/))                                                                                                                                                                                                                                                         |
| iPhone, iPad                      | 16.4 or later, **only as a Home Screen web app** ([WebKit](https://webkit.org/blog/13878/web-push-for-web-apps-on-ios-and-ipados/)) | Yes, it behaves like a native app's notifications ([WebKit](https://webkit.org/blog/13878/web-push-for-web-apps-on-ios-and-ipados/))                                                                                                                                                                                                             |
| Android WebView (in-app browsers) | No ([MDN data](https://github.com/mdn/browser-compat-data/blob/main/api/PushManager.json))                                          | n/a                                                                                                                                                                                                                                                                                                                                              |
| Chrome private browsing           | No notifications ([Chrome Help](https://support.google.com/chrome/answer/3220216?hl=en))                                            | n/a                                                                                                                                                                                                                                                                                                                                              |

"Not delivered while closed" usually means late, not lost: the push service holds the message until the TTL runs out ([RFC 8030, section 5.2](https://www.rfc-editor.org/rfc/rfc8030.txt)).

### iPhone and iPad

- Outside a Home Screen web app, the `Notification` interface does not exist ([MDN data](https://github.com/mdn/browser-compat-data/blob/main/api/Notification.json)). Feature detection therefore cannot tell "never supported" from "would work if installed" (inference).
- Other iOS browsers can offer "Add to Home Screen" from the Share menu since 16.4 ([WebKit](https://webkit.org/blog/13878/web-push-for-web-apps-on-ios-and-ipados/)). The Student has to do this by hand.
- Home Screen web apps keep website data separate from Safari ([WebKit](https://webkit.org/tracking-prevention/)). The Student will probably have to sign in again there (inference).

### Safari on Mac and the 7-day limit

Safari deletes a site's script-writable storage, **including service worker registrations**, after seven days of Safari use without interaction with the site ([WebKit](https://webkit.org/blog/10218/full-third-party-cookie-blocking-and-more/)). WebKit says that losing the service worker makes a standard push subscription useless ([WebKit](https://webkit.org/blog/16535/meet-declarative-web-push/)). Home Screen web apps are exempt ([WebKit](https://webkit.org/tracking-prevention/)).

A Student becomes idle after 7 days without learning. Someone who uses Safari daily but does not open Cadence could lose push at about the time of the first Nudge (inference). **Unverified**: whether granting notification permission or clicking a notification changes the timer. This needs a test on a real Mac.

**Declarative Web Push** avoids the problem: the message is a standard JSON format that the browser shows without a service worker, and removing the service worker does not affect the subscription ([WebKit](https://webkit.org/blog/16535/meet-declarative-web-push/)).

- It shipped in iOS and iPadOS 18.4 and was in the macOS 15.5 beta at announcement ([WebKit](https://webkit.org/blog/16535/meet-declarative-web-push/)).
- `window.pushManager` is listed for Safari 18.4 and Firefox 162, but not Chrome or Edge ([MDN data](https://github.com/mdn/browser-compat-data/blob/main/api/Window.json)).
- The same JSON works everywhere if the service worker also parses it ([WebKit](https://webkit.org/blog/16535/meet-declarative-web-push/)), so supporting both costs little (inference).

## Asking for permission

**When the browser allows it**

- Firefox has required a click, tap or key press since version 72. Without one it shows only a small address bar icon ([Mozilla](https://blog.mozilla.org/futurereleases/2019/11/04/restricting-notification-permission-prompts-in-firefox/)).
- Safari requires a user gesture on Mac ([WebKit](https://webkit.org/blog/12945/meet-web-push/)) and on iOS ([WebKit](https://webkit.org/blog/13878/web-push-for-web-apps-on-ios-and-ipados/)). Apple says to subscribe directly in the gesture's handler ([Apple](https://developer.apple.com/documentation/usernotifications/sending-web-push-notifications-in-web-apps-and-browsers)).
- I found no hard gesture rule for Chrome, but its Lighthouse audit fails pages that ask on load ([Chrome](https://developer.chrome.com/docs/lighthouse/best-practices/notification-on-start)).

**What vendors recommend**

- Ask when the benefit is obvious. Show your own explanation first, and open the real prompt only if the user says yes ([web.dev](https://web.dev/articles/push-notifications-permissions-ux)). Mozilla also encourages this, provided it does not imitate browser UI ([Mozilla](https://blog.mozilla.org/futurereleases/2019/11/04/restricting-notification-permission-prompts-in-firefox/)).
- In Mozilla's 2019 study about 99% of prompts went unaccepted. Prompts that followed an interaction did better: 24% of existing users and 56% of new users accepted the first one ([Mozilla](https://blog.mozilla.org/futurereleases/2019/11/04/restricting-notification-permission-prompts-in-firefox/)). These figures are old and cover all kinds of sites.

**After a denial**

- **Block**: the site cannot ask again. The user has to change it in browser settings ([web.dev](https://web.dev/articles/push-notifications-subscribing-a-user)).
- **Firefox**: the prompt's default refusal has been "Never" since version 70, which hides it permanently ([Mozilla](https://blog.mozilla.org/futurereleases/2019/11/04/restricting-notification-permission-prompts-in-firefox/)).
- **Chrome, prompt dismissed or ignored**: current source blocks requests for 7 days after 3 dismissals or 4 ignores. With the quieter prompt it is 1 dismissal or 2 ignores ([Chromium source](https://chromium.googlesource.com/chromium/src/+/main/components/permissions/permission_decision_auto_blocker.cc)). These are defaults and can change.
- **Chrome's quieter prompt** can switch on automatically for users who usually block, and for sites with very low opt-in rates ([Chromium, 2020](https://blog.chromium.org/2020/01/introducing-quieter-permission-ui-for.html)). Asking badly can therefore make asking harder for everyone (inference).
- **Safari on Mac**: users can also turn off all requests from websites ([Apple](https://support.apple.com/guide/safari/customize-website-notifications-sfri40734/mac)).

"No thanks" on Cadence's own explanation costs nothing with the browser, so it can be offered again later (inference).

## Permission can be taken away later

- Chrome removes notification permission from sites with very low engagement and a high volume of notifications. Installed web apps are exempt, and the user is told ([Google, October 2025](https://blog.google/chromium/automatic-notification-permission/)).
- Google does not publish the thresholds. Current source defaults are an engagement score of 0 with a daily average of at least 4 notifications on Android or 6 on desktop ([Chromium source](https://chromium.googlesource.com/chromium/src/+/main/chrome/common/chrome_features.cc)), averaged over a week ([Chromium source](https://chromium.googlesource.com/chromium/src/+/main/components/permissions/notifications_engagement_service.cc)). Two a day is under both, but Idle Students are the low-engagement group and the defaults can change (inference).
- When permission is revoked, browsers _may_ tell the service worker ([Push API](https://w3c.github.io/push-api/)). The server may first learn of it from a failed send.
- Firefox limits pushes that show no notification; pushes that show one are exempt ([MDN](https://developer.mozilla.org/en-US/docs/Web/API/Push_API)).

## What this means for the open tickets

**#9, channel split and stopping point**

- Push cannot be assumed to reach anyone. "Has a subscription" and "was sent" are knowable; "was delivered" is not, unless the service worker reports back.
- The limit needs a unit: per Student or per device.
- "Ignored" is hard to measure for push. A click can be recorded. A missing click may mean ignored, never delivered or permission gone.
- Without a short TTL or a shared topic, a daily limit on sending is not a daily limit on what a returning Student sees.

**#10, opt-out scope**

- There are three separate off switches: Cadence's setting, the browser's permission and the subscription. Cadence controls the first and can end the third.
- An opt-out held on the server stops push at once, because Cadence does the sending. An email unsubscribe link opened on another device cannot remove the browser subscription, but the server can stop using it.
- Blocking in the browser says nothing about email.
- A settings toggle has to show the state of this browser as well as the Student's preference. They can disagree.

**#11, when to ask**

- It has to be in direct response to a click, while the Student is active.
- There are at least four states to design: can ask, already allowed, blocked, and unsupported. iPhone and iPad add a fifth: "add to Home Screen first".
- Permission is per browser, so a Student who allowed push on a laptop is still unasked on a phone.

## Still unverified

1. Whether Safari's 7-day deletion applies to a site with notification permission.
2. Whether Google's 270-day expiry applies to Chrome web push.
3. Which Firefox versions and Windows installs have the closed-browser companion.
4. Whether Edge receives push while closed on macOS and Linux.
5. Whether `pushsubscriptionchange` is on by default in current Chrome.

Nothing here was tested on real devices.
