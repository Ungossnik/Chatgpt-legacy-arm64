# ChatGPT for Legacy iOS (arm64)

An unofficial arm64 port of [bag-xml/ChatGPT-for-Legacy-iOS](https://github.com/bag-xml/ChatGPT-for-Legacy-iOS), a native Objective-C chat client for old iPhones. This fork runs on 64-bit devices with iOS 12.

All credit for the original app goes to its author. This fork is not affiliated with the original author or any API provider. See the original repository for license information.

## What changed

- Rebuilt for **arm64** (the original shipped only `armv7`/`armv7s`, which iOS 11+ cannot run). Minimum iOS version: **12.0**.
- Removed the prebuilt 32-bit-only libcurl/OpenSSL libraries. The app now uses the system networking stack (TLS 1.2+).
- Fixed interface files and deprecated APIs that fail to build with a current Xcode.
- Disabled the built-in update check.
- Added a GitHub Actions workflow that produces an `.ipa`.

## Limitations

- The UI was designed for 320 pt-wide screens, so on iPhone 6 and newer it runs in zoomed mode.
- Not extensively tested: expect rough edges.

## Usage

1. Get an API key from your API provider and add credit to your account if required.
2. Install the app (see below).
3. Open the app's page in the iOS **Settings** app, enter your API key and the model name, then open the app and log in.

## Building

The project is built in the cloud, no Mac needed:

1. Open the **Actions** tab, choose **Build arm64 IPA**, and click **Run workflow**.
2. When it finishes, download the `ChatGPT-arm64-ipa` artifact (a zip containing `ChatGPT-arm64.ipa`).

The build is unsigned and only fake-signed with `ldid`, so it is meant for jailbroken devices.

## Installing

On a jailbroken device with [AppSync Unified](https://github.com/akemin-dayo/AppSync) installed, open the `.ipa` in Filza (or any IPA installer) and tap **Install**.

## Disclaimer

Provided as is, without warranty. You are responsible for your API usage and costs.
