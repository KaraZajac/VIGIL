<div align="center">

<img src="docs/logo.png" alt="VIGIL" width="96" height="96" />

# VIGIL

**What's been following you?**

</div>

A native Android (Kotlin) app that watches for personal item-trackers — Apple
AirTags, Tile, Samsung Galaxy SmartTags, and Google Find My Device / DULT tags —
that are **travelling with you over time**. It is the temporal counterpart to
[OVERWATCH](https://github.com/KaraZajac/OVERWATCH):

> **OVERWATCH is spatial** — *what surveillance is watching this place, right now.*
> **VIGIL is temporal** — *what has been with me, across time and places.*

A tracker being *near* you means nothing — trackers are everywhere. The signal is
**persistence**: the same device seen at many of *your* distinct locations, over a
sustained window. VIGIL is built around that idea.

A tracker doesn't have to be one of those brands, so VIGIL also lists every
**other Bluetooth Low Energy device** it hears (headphones, watches, beacons,
anything) and flags the ones that stay close while you move. That check has
hard limits, the main one being that it can only follow a device that keeps the
same Bluetooth address; see [Other Bluetooth devices](#other-bluetooth-devices).

> ⚠️ **Prototype / work in progress.** The scanning, parsing, temporal store,
> co-movement engine, allowlist, and learned baseline are in place; the app builds
> in CI. Wire-format offsets come from published reverse-engineering (see the
> [paper](paper/vigil.md), §3); they and the detection thresholds need validation
> against real hardware (see [Status](#status)).

---

## Screenshots

<p align="center">
  <img src="docs/screenshots/main.png" width="230" alt="VIGIL main screen on a real phone: an All quiet card, the sensitivity selector set to High, and an Active list of 15 nearby trackers, DULT and Apple Find My at the top, each Seen nearby, with It's mine buttons" />
  &nbsp;
  <img src="docs/screenshots/finder-searching.png" width="230" alt="Hot/cold finder searching for a simulated Google Find My Device tag on an Android emulator: Searching… walk around, no signal yet" />
  &nbsp;
  <img src="docs/screenshots/finder-close.png" width="230" alt="Finder homing in on a simulated Google Find My Device tag on an Android emulator: Very close, minus 58 dBm, with Make it ring" />
</p>

<p align="center"><sub>The watch list &nbsp;·&nbsp; the hot/cold finder searching &nbsp;·&nbsp; homing in on a tracker, with “Make it ring”</sub></p>

<p align="center"><sub>All three are VIGIL 0.1.14. The watch list is from a real phone, with real trackers nearby; 0.1.15 relabels it and adds the list of other Bluetooth devices below. The two finder shots are on an Android emulator, with a simulated Google Find My Device tag. The screens are the real app; the tag isn't.</sub></p>

## Privacy first — fully offline

VIGIL requests **no `INTERNET` permission at all.** There is no server, no account,
no telemetry. Every tracker, every sighting, and the entire learned baseline live
in an on-device SQLite database. VIGIL never transmits them and cloud backup is
off; they leave the phone only if you export an evidence report yourself.
Sightings older than 14 days are deleted while VIGIL is watching (when you start
it, then every 6 hours), so they stay on the phone while it's stopped. Other
Bluetooth devices and their sightings go after 48 hours on the same schedule,
except a device that raised an alert (kept like a tracker until you clear Alert
history) and the row of a device you marked as yours. Alerts, with their
locations, stay until you clear Alert history, and learned places stay until you clear the app's storage. To label
your own things, VIGIL reads the list of devices paired with the phone; it shows
the label and stores nothing from that list.
**Detection listens to what trackers already broadcast and never connects to
them.** The one exception is the user-initiated **"Make it ring"** action, which
connects to a tracker you already suspect and asks it to play a sound (the way
Apple and the DULT standard let someone find a tag that isn't theirs). Your
phone's Bluetooth scan can send generic scan requests, as any scan does, but VIGIL
sends no data anywhere.

---

## What it detects

Four native BLE wire formats today, plus the emerging unified DULT format. VIGIL
recognises each ecosystem and, where the ecosystem signals it, filters to the
**separated-from-owner** state — the only state in which a following tracker is
detectable (see the paper, §2.1). VIGIL takes that flag on trust, so a modified
tag that always claims its owner is nearby is never escalated. Tile has no such
flag, so every Tile is checked.

| Ecosystem | BLE signature | Separated-state signal | Passive re-link window |
|---|---|---|---|
| **Apple Find My / AirTag** | mfg data, company `0x004C`, type `0x12` | status byte "maintained" bit cleared | ~24 h (key static per day) |
| **Google Find My Device** | service data `0xFEAA`, frame `0x40`/`0x41` | frame `0x41` = separated (cleartext) | ~24 h once separated |
| **Samsung Galaxy SmartTag** | service data `0xFD5A` | state byte (lost / overmature-lost) | ~24 h once overmature |
| **Tile** | service data `0xFEED` / `0xFEEC` / `0xFE84` | none — static MAC, always findable | indefinite (static MAC) |
| **DULT (unified, emerging)** | service data `0xFCB2` | near-owner bit (byte 14 LSB) | ~24 h separated |

Chipolo, Pebblebee, eufy, Motorola, etc. inherit the signature of whichever
network (Apple or Google) their SKU joined — VIGIL detects the **network**.

## How it decides

VIGIL stores at most one sighting per tracker every 15 seconds, tagged with the
phone's current location fix when it has one, and judges each tracker's last 24
hours. Once VIGIL has seen it separated from its owner (a Tile always counts), a
tracker becomes `SUSPICIOUS`
with three spaced sightings and a peak that passed the RSSI gate, and `ALERTING` —
the only state that notifies — when it clears the full **co-movement test**:

- **≥ 3 sightings**, each counted once per 15 minutes, or sooner if you have
  moved to a different place since the last one counted, across
- **≥ N distinct places** (N = 2/3/4 by sensitivity), over
- **≥ T minutes** (30/45/90 by sensitivity), **and**
- an **RSSI proximity gate** — its peak signal must have reached −85 dBm at
  least once at the default setting (−90/−80 on High/Low). AirGuard has no such
  check, but it's a coarse one: a tag can clear it from tens of metres away. What
  stops "a Tile in the next car at a few red lights" is the time: it has to stay
  with you for half an hour or more. It may show as Watching while it does.

Two positions are different places when they are over 300 m apart and further
apart than their location fixes could be wrong by. A place seen for one position
only, between positions somewhere else, is taken for a bad fix and not counted.
Places used to be geohash-7 cells (about 150 m squares), and counting was by the
clock alone. Day-long replays through the real tracker path
(`eval/TrackerDayEvalTest.kt`; simulated days with a perfect radio, not field
data) showed what that cost:

| Scenario | Before | Now |
|---|---|---|
| A separated tag next door, heard all evening while the phone's position wanders 25 m | alerted on High in 36 of 50 homes | no alert |
| The same with 100 m of wander | alerted in every home, at every setting | no alert |
| A tag in the car on commutes of 4 to 14 minutes, departures varying by ±20 min | first flagged a day or more later | flagged on the first drive home |
| A tag in a bag from 08:00 | High 08:30, Medium 08:45, Low 09:30 | unchanged |

VIGIL needs location on: without a current fix it can't count places or
movement, so none of its detectors can alert. With the phone's Location switch
off it hears nothing at all: Android then gives VIGIL no Bluetooth scan results
(its scans are not declared "never for location", since it geotags what it
hears). The app and its notification say so instead of showing all quiet, and
the scans are started afresh when Location comes back, because a scan started
while Location was off stayed deaf afterwards on the Android 16 emulator.

Android 14 and later move a scan that has run for several minutes into
low-power mode, which listens about a tenth of the time. Android's default is 10
minutes, and a phone's configuration can change it: it was 5 minutes on the
Android 14 emulator image and 10 on Android 16's. VIGIL starts its tracker scan
afresh every 4 minutes to stay at full rate, which only helps where the limit is
longer than that. It costs battery, and how much has not been measured. While the
phone sleeps with nothing to wake VIGIL, the restart waits for the next wake.

Two trust signals suppress false alarms:

- **Allowlist ("This is mine").** Tap a tracker to mark it approved — your own
  AirTag, your partner's Tile — and VIGIL stops alerting on that identity. Tiles
  keep one identity; other tags change theirs at least daily and can come back as
  a new device.
- **Learned offline baseline.** VIGIL learns the places you spend time (home,
  work) as *anchors*. A tracker seen at an anchor on three different days, without
  moving with you, is auto-marked **Known (usual places)**, entirely on-device. In
  practice that's Tiles, the only tags that keep one identity for days; other
  household tags stay quiet because they don't travel with you, or report being
  near their owner.

## Other Bluetooth devices

A tracker can be built on any Bluetooth chip, or belong to a network VIGIL has no
parser for. To a scanner it is then just another Bluetooth device, like a pair of
headphones. So VIGIL lists everything else it hears under **Other devices
nearby**, and runs a second, stricter co-movement test on it. Each row shows what
the device broadcasts about itself (name, maker, the end of its address), whether
it is paired with this phone, and the same **It's mine** button trackers have. The
section has its own switch and is on by default.

- **Listening.** About every 2 minutes VIGIL listens for everything for 12
  seconds or a little longer. A device at −90 dBm or better is logged when it is
  new, when the phone has moved 100 m since its last entry (or has a location fix
  where that entry had none), or after 5 minutes; at most 96 per sweep, strongest
  first. Anything else heard only updates "last heard". A sleeping phone may
  stretch the 2 minutes; by how much has not been measured. No sweep runs while
  the tracker scan is down or Location is off.
- **Identity.** A device is its Bluetooth address and nothing else.
- **Close only.** A sighting counts only at −85 / −80 / −75 dBm or stronger (High /
  Medium / Low). Two positions are different places when they are over 300 m
  apart and further apart than their location fixes could be wrong by. A place
  seen for one position only, between positions somewhere else, is taken for a
  bad fix and not counted, and a fix that claims to be worse than 5 km places
  nothing.
- **Watching** needs 2 places and 15 minutes. **Moving with you**, the only state
  that notifies, needs **3 / 4 / 5 places over 1 / 2 / 3 hours** with 4 / 5 / 6
  counted sightings. A sighting counts once per 15 minutes, or sooner if you have
  moved to a different place since the last one counted.
- **The alert** is its own, quieter notification. It says a device "may be
  moving with you" and never says "tracker". One device alerts at most once every
  4 hours. Marking a device as yours takes it out of the notification.

What that does, in day-long scenario replays (`eval/NearbyDeviceEvalTest.kt`).
These pin down the logic. They are not field data: none of this has run on a
real phone against real devices yet.

| Scenario | High | Medium | Low |
|---|---|---|---|
| In a bag, with you from 08:00 | flagged ~09:00 | ~10:00 | ~11:00 |
| In the car, heard only while driving, 12 min or more each way | on the drive home | on the drive home | on the drive home |
| Same, 8 min each way | on the drive home | on the drive home | **missed** |
| Same, 6 min each way | on the drive home | **missed** | **missed** |
| Same, 4 min each way | **missed** | **missed** | **missed** |
| In the car but faint (−82 dBm) | on the drive home | **missed** | **missed** |
| A stranger's device near you for one ride of 70 min | *false alarm* | quiet | quiet |
| The same stranger on your train, both ways (25 min) | *false alarm* | *false alarm* | *false alarm* |
| A colleague beside you all day, lunch and coffee included | *false alarm* | quiet | quiet |
| A neighbour's TV, a shop beacon you pass daily | quiet | quiet | quiet |
| Anything that changes its address every 15 min | **missed** | **missed** | **missed** |
| No location fix | **missed** | **missed** | **missed** |

What it can't do, however it is tuned:

- **Follow a device that changes its address.** Phones and watches do, regularly
  (the Bluetooth standard suggests every 15 minutes), so do some earbuds and other
  accessories, and a tracker built to hide can too. Each new
  address is a new device. This is the biggest gap, and the reason this list is a
  second net, not a replacement for the tracker formats above.
- **Tell a planted device from one that is simply travelling with you.** Your own
  things, a companion's, a regular fellow commuter's, or a bus's own beacon give
  exactly the pattern a planted device gives. Your own fixed-address gear will be
  flagged, and flagged again on later days, until you mark it.
- **Hear Bluetooth Classic.** Only Bluetooth Low Energy broadcasts are heard.
  Many headphones and speakers send them as well as their audio link; some don't,
  and those never appear.
- **Vouch for the label.** Name, maker and address are whatever the device says.

## Finding a tracker

Tap any tracker for two ways to physically locate it:
- **Make it ring** — connects over GATT, asks the tracker to play its own sound,
  and reports what it answered: only a success reply counts as ringing, and a
  refusal (which a tag near its owner must send) shows as a refusal. An AirTag
  sends no reply, so VIGIL reports its command as accepted, and takes the AirTag
  hanging up as the sign it played its sound — by then the sound may be over.
  Supported: AirTags (native `0xAF` command), Google Find My Device and DULT tags
  (Chipolo, Pebblebee, eufy, Motorola), and Apple Find My accessories. Samsung
  SmartTag and Tile expose no non-owner ring, so VIGIL points you to the
  SmartThings / Tile app instead.
- **Hot/cold finder** — a passive proximity meter that turns live signal strength into
  a warmer/colder readout. It still works on **silent or modified tags that refuse to
  ring**, which is exactly when you need it most.

## The hard part — catching clones (problem #1)

Every shipping detector (AirGuard, iOS, Android's built-in) keys on **device
identity**, so a key-rotating clone looks like a stream of one-off devices to every
one of them. Positive Security's *Find You* (2022) holds ~2,000 Find My keys and
sends one beacon per key, one beacon every 30 s, so a key recurs only every ~17
hours. An iPhone user carried it for five days, and neither their iPhone nor their
roommate's raised an alert. Apple's Tracker Detect scan didn't show it, and
AirGuard's manual scan listed it as a new device per beacon; AirGuard's background
mode wasn't tested.

VIGIL's headline goal is to detect the **attack, not the device**: a rotating
clone is one physical radio that stays close and moves with you while its identity
churns thousands of times faster than any standards-compliant tracker is allowed
to. If it keeps advertising, that is an unbroken, close-range, co-moving RF
*presence*, whatever ID it shows. The full algorithm — a CUSUM churn
trigger, an identity-agnostic presence-track confirmer, and a co-movement gate,
plus the "identity-path × churn-path squeeze" meant to leave no safe rotation
rate — is designed in **[docs/detection-rotation-clone.md](docs/detection-rotation-clone.md)**.
A first version is implemented in `detect/PresenceEngine.kt` and wired into the
scan service to raise a distinct rotating-tracker alert.

**What it catches today**, measured in an offline replay harness on synthetic
traces (`app/src/test/kotlin/org/soulstone/vigil/eval/`): a clone that switches
keys every 30 s and advertises every 2 s without pausing is confirmed in about 6
minutes of walking, with no alert in dense-urban, at-home or rush-hour-transit
ambient traces.

**What it doesn't:** the published *Find You* firmware. It sends each key in a
single beacon and then stays silent for 30 s, and any silence over 20 s ends the
clone detector's run, so every beacon starts again from zero; no key comes back
soon enough for the identity path either. Replayed with that timing, every beacon
heard, neither path alerts. The squeeze isn't closed by the shipped thresholds
either. A tracker that rotates every ~85 seconds to ~45 minutes evades both
detectors at the default sensitivity (to 30 min on High, 90 min on Low), and a
fast-rotating clone that cycles its radio on and off (30 s on, 30 s off in the
harness) is never detected, for the same 20-second reason. All of this is open
work, and none of these results has been checked against real RF yet — the
Flipper Zero emitter in [`flipper/vigil_emitter/`](flipper/vigil_emitter/) exists
to do that.

## Architecture

VIGIL reuses OVERWATCH's proven scanning stack and diverges where the temporal
mission demands it (a persistent database instead of an in-memory store).

```
scan/TrackerSignatures.kt   BLE hex signatures for every ecosystem
scan/TrackerParser.kt       ScanResult -> TrackerObservation (five wire formats, incl. DULT)
scan/BleTrackerScanner.kt   filtered BLE scan (screen-off capable) -> observations
scan/NearbyDeviceScanner.kt every other BLE device, in short periodic sweeps
scan/NearbyDeviceParser.kt  ScanResult -> observation keyed on the address
scan/LeScanClient.kt        shared scan start/stop/restart + Android's start quota
service/ScanService.kt      foreground service; geotags + persists + alerts
data/db/VigilDatabase.kt    Room: trackers, sightings, alerts, baseline places
data/TrackerRepository.kt   ingest + baseline + evaluate on every sighting
data/settings/Settings.kt   preferences + a durable copy of the allowlist
detect/CoMovementEvaluator  the temporal co-movement test + RSSI proximity gate
detect/NearbyDeviceEvaluator  the stricter co-movement test for other devices
detect/NearbyThrottle.kt    which swept devices are worth logging
detect/PresenceEngine.kt    identity-agnostic rotation-clone engine (v1)
detect/BaselineManager.kt   learns anchor places -> auto-trusts static-ID tags seen there
ring/TrackerRinger.kt       user-initiated GATT "Make it ring"
ring/RingReply.kt           parses the tracker's reply to the ring command
data/location/LocationProvider.kt   fused location (ported from OVERWATCH)
ui/ + MainActivity.kt       Compose UI (Catppuccin Mocha)
```

## Paper

A full technical write-up — the per-ecosystem detection methodology (how VIGIL
tracks each tracker type) and the harder modeling engine for what AirGuard and the
built-in detectors miss — is in **[paper/vigil.md](paper/vigil.md)**.

## Build

Standard Android/Gradle. Run Gradle with JDK 17 or 21 (CI uses 17; Gradle 8.11
won't start on the newest JDKs) and an Android SDK: copy `local.properties.example`
to `local.properties` and set `sdk.dir`. A committed debug keystore signs CI and
local builds identically.

```bash
./gradlew :app:testDebugUnitTest   # unit tests, including the offline detection eval
./gradlew :app:assembleDebug
# APK -> app/build/outputs/apk/debug/app-debug.apk
```

CI (`.github/workflows/build.yml`) runs the unit tests (including the offline
detection eval), then builds a debug APK on every push and attaches it to a GitHub
Release on `v*` tags.

## Status

Prototype. In place: BLE scan + filters, per-ecosystem parsing, Room temporal
store, co-movement evaluator with RSSI gate, allowlist, learned baseline, the
rotation-clone presence engine (v1, unit-tested), foreground service, Compose UI,
"Make it ring" over GATT, evidence export, and the list and co-movement check of
other Bluetooth devices (unit-tested on scenario replays and run on emulators with
simulated devices; not yet on a phone).
**Not yet:** closing the squeeze gap and duty-cycle evasion described above,
watching across days (the identity test looks back 24 h and the clone engine
starts fresh each session), restarting after a reboot, field-tuning the clone
engine on real captures, DULT get-identifier, and empirical validation. Before
trusting the parser, capture real devices with nRF Connect — the SmartTag2 offsets
are inferred from gen-1, and the Tile/AirTag reversing is a couple of years old.

## Credits & prior art

Stands on the shoulders of **[AirGuard](https://github.com/seemoo-lab/AirGuard)**
(TU Darmstadt / Seemoo-lab) and the SEEMOO Find My research, the IETF **DULT**
working group, Adam Catley's AirTag teardown, and Positive Security's *Find You*
clone research. VIGIL's aim is to go *beyond* AirGuard on the attacks it
structurally cannot catch — see the design doc. Maker names for other Bluetooth
devices come from the Bluetooth SIG's Assigned Numbers company identifier list,
bundled as `app/src/main/assets/bt_company_ids.tsv` (`tools/sig2tsv.py` rebuilds
it from the SIG's file).

## Community

Questions and ideas are welcome in this project's thread in [The Abyss](https://discord.gg/TGh8Ww2acj), my Discord server for cybersecurity, geopolitics, elections and privacy.

## License

VIGIL is released under the [BSD 3-Clause License](LICENSE). The web fonts in
`docs/fonts/` are separately licensed under the SIL Open Font License 1.1; see
[`docs/fonts/OFL.txt`](docs/fonts/OFL.txt).
