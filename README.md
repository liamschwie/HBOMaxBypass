<p align="center">
  <img src="icon.png" width="128" alt="HBOMaxBypass icon">
</p>

<h1 align="center">HBOMaxBypass</h1>

<p align="center">A jailbreak tweak to bypass the forced upgrade screen in the HBO Max app on older iOS versions.</p>

<p align="center">
  <a href="https://github.com/liamschwie/HBOMaxBypass/releases"><img src="https://img.shields.io/github/v/release/liamschwie/HBOMaxBypass?include_prereleases&label=release&color=7c3aed" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/iOS-15.0%2B-7c3aed" alt="iOS 15.0+">
  <img src="https://img.shields.io/badge/jailbreak-rootful%20%7C%20rootless%20%7C%20roothide-7c3aed" alt="Rootful, rootless and RootHide">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-GPLv3-7c3aed" alt="GPLv3"></a>
</p>

## How It Works

When HBO Max launches, it fetches feature flags from `discomax.com/labs/api/v1/sessions/feature-flags/decisions`. The response contains a `force-upgrade` flag with a `maxVersion` field — any app version at or below this value is blocked with a "Get the Newest Version" screen.

HBOMaxBypass intercepts this API response and sets `maxVersion` to `0.0.0`, meaning no app version will ever trigger the force upgrade. It also spoofs `UIDevice.systemVersion` to `16.4` in case the app checks the iOS version locally.

## Compatible Versions

HBOMaxBypass has been tested with the last app version that supports iOS 16.2. To find and install a compatible version:

```bash
brew install ipatool ideviceinstaller
ipatool auth login -e <your-apple-id>
ipatool list-versions -b com.wbd.stream
# Find a version that supports your iOS, then:
ipatool download -b com.wbd.stream --external-version-id <VERSION_ID>
ideviceinstaller install com.wbd.stream_*.ipa
```

The tweak should work with any older version of the app that can launch on your iOS version but is blocked by the force upgrade screen.

## Installation

### From a .deb (Releases)

1. Download the package for your jailbreak from [Releases](https://github.com/liamschwie/HBOMaxBypass/releases):

   | Jailbreak | Package ends in |
   | --- | --- |
   | Rootless (Dopamine, palera1n) | `_iphoneos-arm64.deb` |
   | RootHide (Dopamine RootHide, Relaxin) | `_iphoneos-arm64e.deb` |
   | Rootful (unc0ver, checkra1n, palera1n rootful) | `_iphoneos-arm.deb` |

2. Install it with Sileo, Zebra, or Filza.
3. Fully close and reopen HBO Max.

### Building from source

Requires [Theos](https://theos.dev/docs/installation). RootHide packages also need [RootHide Theos](https://github.com/roothide/theos).

```bash
git clone https://github.com/liamschwie/HBOMaxBypass.git
cd HBOMaxBypass
make package FINALPACKAGE=1    # rootless package in packages/
./scripts/build-release.sh     # rootful, rootless and RootHide packages in packages/
```

## Technical Details

The tweak hooks two things:

1. **`UIDevice systemVersion`** — Returns `16.4` instead of the real iOS version, bypassing any local OS version checks within the app.

2. **`NSURLSession dataTaskWithRequest:completionHandler:`** — Intercepts responses from the feature flags API endpoint. When the response contains the `force-upgrade` flag, it uses a regex to replace `"maxVersion":"<any-value>"` with `"maxVersion":"0.0.0"` before the app processes it.

## Requirements

- Jailbroken iOS 15.0 or later (rootful, rootless, or RootHide)
- A tweak injection platform such as ElleKit, Substitute, or Substrate
- A compatible version of the HBO Max app, installed with `ideviceinstaller` or the App Store

## License

This project is made available under the [GNU GPLv3](LICENSE).

<sub>Made by [liamschwie](https://github.com/liamschwie) · [More tweaks](https://github.com/search?q=user%3Aliamschwie+topic%3Ajailbreak-tweak&type=repositories)</sub>
