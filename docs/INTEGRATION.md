# EE Gateway SDK for iOS — Integration Guide

Turn the iPhones running your app into Encrypted Energy gateways. Two
lines:

```swift
EEGateway.configure(.gatewayToken(token: tokenFromYourBackend))
EEGateway.start()
```

No signup screens, no new permission prompts,
no EE credential in your binary. Your app keeps owning the user experience;
the SDK scans for sensor beacons in the background, stamps them with a
fresh GPS fix, and forwards them. You get paid per unique device covered
per day.

## Requirements

- iOS 15+, Swift Package Manager. Zero dependencies.
- Your app already holds Bluetooth and location grants (tracker,
  fitness, automotive, and field-ops apps do).
- Info.plist: `NSBluetoothAlwaysUsageDescription`, your existing location
  usage strings, and the `bluetooth-central` background mode. Add the
  `location` background mode too: without it the fix stream stops when
  your app leaves the foreground, the SDK drops what it can't stamp, and
  backgrounded is where most coverage happens.

## Install

Xcode → File → Add Package Dependencies → this repository. One product:
`EEGatewaySDK`.

## Earning while the app is closed

Most coverage happens while the phone rides in a pocket with your app
backgrounded. With `bluetooth-central` and `location` both declared, the
SDK keeps hearing, stamping, and forwarding there, and there's no
keep-alive trick to add: the 2 background modes are the whole story on
iOS.

Expect backgrounded phones to report slower than foregrounded ones. iOS
coalesces background BLE delivery, so the same beacon traffic surfaces
at a lower rate; the packets still land. Low Power Mode parks the scanner
until it lifts, and heartbeats report the pause as `scan_mode: "paused"`.
A force-quit stops everything until the next launch, so on your dashboard
it reads as the gateway going quiet.

## Identity: three modes

**Enrollment (production, no backend).** You generate one non-secret
enrollment key in your org settings and compile it into your app. Every
install registers itself into your org on first run. No token server, no
per-device provisioning, no claim step.

```swift
EEGateway.configure(.enrollment(enrollmentKey: "ee_enroll_..."))
try EEGateway.start()
```

That's the whole integration. The SDK generates a stable install id,
calls the enroll endpoint, stores the returned `ee_live_` token in the
Keychain, and reuses it on every later launch. A reinstall re-enrolls
and the install id converges on the same gateway, so you don't collect
orphans.

The key is safe to ship in your binary. Bounty credit is deduped on our
side, so a leaked key can register junk gateways but can't earn or steal
anything, and you can revoke it in org settings any time. Generate,
label, and revoke keys at Settings, App enrollment keys. Pick this mode
unless you already run a backend that wants to name and manage each
gateway itself.

**Gateway token (production, managed fleet).** Your backend provisions one gateway per
device through the EE Org API and hands each device its `ee_live_` token
over your own authenticated channel. Same pattern as push-token
registration: one call per install, ever — the SDK persists the token in
the Keychain, so later launches never touch this endpoint.

```bash
curl -X POST https://encryptedenergy.com/api/v1/org/gateways \
  -H "Authorization: Bearer $EE_ORG_KEY" \
  -H "Content-Type: application/json" \
  -d '{"name": "van-042"}'
```

```json
{
  "ok": true,
  "gateway": { "uuid": "...", "public_id": "ee_gw_...", "name": "van-042", "status": "pending" },
  "token": { "id": 42, "name": "van-042 initial token", "key": "ee_live_..." }
}
```

`token.key` is plaintext exactly once, in this response; store it on
your backend keyed to the install so a reinstall gets its existing
token back instead of minting an orphan gateway. The org key stays on
your servers. The device token is proven against the
server before it's ever persisted, so a revoked or mistyped token can't
poison a phone. Rotation: hand the device a new token, call
`configure` + `start` again. Every endpoint (list, show, rotate,
revoke) is in the
[org API reference](https://encryptedenergy.com/docs#org-api).

API-created gateways default to `"email_alerts": false`: fleet installs
go quiet every shift end, and nobody wants a thousand outage emails. Pass
`"email_alerts": true` on create to opt a specific gateway in.

**Self-mint (demo).** `EEGateway.configure(.selfMint())` and the device
creates its own identity on first run. Great for kicking the tires, but
it mints a fresh org per device, which skews fleet payouts, so it isn't
a production path. Use Enrollment instead when you want no backend but
correct economics.

## The contract

- **The SDK never throws and never prompts.** `start()` without the grants
  parks in `awaitingPermissions` and advances to `running` by itself the
  moment your permission flow completes. A revoked grant mid-run returns it
  to `awaitingPermissions`, same deal in reverse.
- **Status is observable, not polled.** `EEGateway.setListener { status in
  ... }` delivers on the main queue, coalesced to about once per second no
  matter how dense the beacon traffic gets.
- **Battery is a contract, not a hope.** Heartbeats every 3 minutes.
  Background scanning is filtered to the EE service UUID and coalesced by
  iOS itself. The scanner parks in Low Power Mode and whenever the fix
  stream dies for 5 minutes (packets it can't stamp are wasted radio),
  resuming on its own; heartbeats report `scan_mode: "paused"` so your
  fleet view stays accurate. Packets queue locally (bounded) and upload in
  batches on a 10 second cadence; an offline phone holds up to 1,000
  packets and drains oldest-first when the network returns, and a
  rate-limited server backs the uploader off 60 s doubling to 15 min
  instead of being hammered.
- **There's a fleet kill switch.** One `gateways_paused` flag on your org
  (we flip it on request; self-serve toggle coming) parks every SDK phone
  within one heartbeat: scanning and upload stop, heartbeats keep flowing
  so un-pausing takes effect just as fast. No app release needed.

## What you can read

`EEGateway.status()` / the listener give you: lifecycle state
(`unconfigured / ready / awaitingPermissions / running / pausedRemote /
stopped`), pings heard, packets forwarded, local queue depth, the gateway's
public id, and the last successful heartbeat time. Fleet-side, every phone
reports as `worker_version: ee-sdk-ios/<version>` so you and EE ops can
tell SDK traffic from first-party apps at a glance.

## Sample app

`Sample/` in this repo is a one-screen host app showing the permission
flow, both identity modes, and live status. `Sample/README.md` has the
10-minute Xcode setup.

---

*Android counterpart: `Encrypted-Energy/ee-sdk-android`.*
