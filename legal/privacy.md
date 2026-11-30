# Stecho — Privacy Policy

_Last updated: 30 November 2026_

Stecho is an iOS app and iMessage extension that hides a voice note,
a text or a location inside an ordinary photo using on-device
steganography and encryption. This document describes what data
Stecho does and does not collect.

## TL;DR

- Stecho has **no servers**, **no accounts**, **no analytics**,
  **no advertising**, **no third-party tracking SDKs**.
- Everything you create — voice notes, text, carrier photos,
  passwords — stays on your device.
- Apart from App Store purchases, Stecho reaches the network only for
  maps, and only after you tap (see below).

## Data we collect

**None.** Stecho does not transmit any personal data to its developer
or to any third party for our own use.

## Data stored on your device

| What | Where | Encrypted at rest |
|---|---|---|
| Passwords you choose to save, with the name you give each one and the chats it is for | iOS Keychain, this device only | Yes (Keychain) |
| App settings (encryption on/off, biometrics on/off, etc.) | App Group `UserDefaults` | No |
| Voice notes you record before sending | App Group container (transient — discarded once sent or composer dismissed) | No (iOS file protection only) |

Stecho does **not** keep its own copy of the photos you choose as
carriers — they come from your iOS Photos library or camera each time,
are converted to a steganographic JPEG in memory, and the result is
handed straight to iMessage. The original photo is unaffected.

Deleting the app removes everything in the App Group container. iOS
keeps Keychain items after an app is deleted; Stecho erases its saved
passwords the next time it is installed on this device. Until then they
stay in this device's Keychain, where no other app can read them.

## Outbound network requests

**Stecho has no server and sends nothing on its own.** The photo you
send leaves your device only through Apple's iMessage service, which
Apple operates. Stecho never uploads your voice notes, texts or photos
anywhere.

Apart from purchases (see Purchases), a few things reach the network.
Each happens only after you tap, and each goes to the service named
here, never to Stecho:

- **A link you tap** (the Terms of Use, this Privacy Policy, the
  website, the specification) opens in Safari.
- **Pick on Map**, when you attach a place: Stecho first asks, as it
  does before showing a map; "Always show maps" there also covers the
  maps in messages you read. Once you agree, Apple Maps loads the map
  you look at, and what you type in its search goes to Apple as you
  type. Its "My location" button shows where you are while the map is
  open.
- **Current Location**, when you attach a place: iOS asks your
  permission the first time, then gives Stecho your position once.
  Stecho writes it into your hidden message as coordinates and keeps
  no other copy.
- **Show map**, when you read a hidden message that has a place:
  Stecho asks Apple Maps for a picture of about one kilometre around
  it. Tapping the coordinates in the hidden message asks the same
  question. Until you agree, nothing is requested, unless you chose
  "Always show maps" on either question or turned on "Show maps
  without asking" in Settings. A map link from Apple Maps, Google
  Maps, Yandex Maps or Waze stays plain text; if it carries
  coordinates it gets the same card.
- **Open in Maps**, a button under the map once it is shown: Stecho
  opens for a moment and passes the place's coordinates to the Maps
  app, never the address of a link from another map site.

Any other web address inside a hidden message stays plain text and
opens nothing.

Apple sees these map requests from your IP address, as it does for any
app that shows a map. To keep a place away from Apple, leave "Show
maps without asking" off and answer Cancel when Stecho asks. Copy, on
the same card, puts the coordinates on this device's pasteboard and
sends nothing.

## Location

The Messages extension asks for location access ("While Using the
App") only when you choose Current Location, or "My location" on the
map, to attach a place. Stecho puts the position into the hidden
message you are writing and sends it nowhere itself; it leaves your
device only inside the photo you send. The app itself never asks for
location. If you deny access, you can still pick a place on the map.

## Camera and Photos library

Stecho requests Photos library access only when you choose a photo
from your library as a carrier, and Camera access only when you choose
to take a fresh photo in the moment, or to scan a partner's QR code
when you pair a shared password. In every case the image is processed
on device. If you deny either permission, the other input sources
remain available.

## Microphone

Stecho requests microphone access only when you tap **Record** in the
iMessage extension to compose a voice note. The audio is encoded with
Opus, embedded into the chosen carrier JPEG on device, and the raw
recording is discarded once the message is sent.

## Face ID / Touch ID

Stecho uses biometric authentication only to gate its settings and
saved passwords and, if you turn it on, writing and reading secrets in
the iMessage extension. Authentication happens entirely
through Apple's `LocalAuthentication` framework; Stecho never sees
your biometric data.

## Purchases

In-app purchases (Stecho Pro monthly, yearly and lifetime, and Donate)
are processed by Apple via StoreKit. Stecho sees only
which of its products your Apple Account owns, as StoreKit reports it on
the device.
We do not receive your name, email, payment details, or App Store
account.

## What Stecho cannot protect against

The full list is in the threat model:
<https://github.com/axlerk/stecho-protocol/blob/main/THREAT_MODEL.md>.
Short version: with a password, Stecho protects what the message says
(AES-256-GCM, key derived with PBKDF2, 600 000 iterations). It does not
hide from statistical analysis that a photo may carry something, and it
cannot protect a phone that someone else can unlock or that runs
spyware.

## Children

Stecho is not directed at children under 13 and does not knowingly
collect data from them. Age rating: 4+.

## Changes to this policy

Updates will be published at this URL with a new "Last updated" date.

## Contact and data controller

Privacy questions, deletion requests, or anything else:

**Individual Entrepreneur Pavel Khudiakov** (Tbilisi, Georgia)
Email: hello@onegoodman.studio

The full registered address is on file with the Apple App Store and is
disclosed to regulators on request.
