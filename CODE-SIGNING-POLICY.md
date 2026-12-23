# Code signing policy

## Windows

The Windows installer (the `.msi` inside `EliteIntelBridge-Setup-<version>-win-x64-msi.zip`) and the program it installs (`eliteintelbridge.exe`) carry a signature made with a certificate of our own, not one from a certificate authority. Windows does not know that certificate, so it treats the file like an unsigned one: SmartScreen can show "Unknown publisher" the first time (choose "More info", then "Run anyway"). Do not install our certificate to make the message go away; check the file by its SHA256 below instead.

To see whether a file is signed: right-click it, choose Properties, and look for a **Digital Signatures** tab, or run in PowerShell:

```
Get-AuthenticodeSignature .\EliteIntelBridge-Setup-<version>-win-x64.msi
```

For the current builds `Status` is not `Valid`, because Windows does not trust the certificate. It will be `Valid` once a build is signed with a certificate from a certificate authority.

## macOS

In a release, the macOS app and its `.dmg` are signed with an Apple Developer ID certificate and notarized by Apple, so macOS opens them like any other downloaded app. The Developer ID belongs to the person who runs the project for Take Two Partners, LLC, so the signature shows that person's name and not the company's; a later version may be signed by Take Two Partners, LLC.

A prerelease can have an ad-hoc signature only. macOS refuses such a build on the first start until you allow it: try to open it once, then choose "Open Anyway" under System Settings > Privacy & Security. Such a build is still checked by its SHA256 below.

To see how an app is signed, run in Terminal:

```
codesign -dv --verbose=2 "/Applications/Elite Intel Bridge.app"
spctl -a -t exec -vv "/Applications/Elite Intel Bridge.app"
```

A Developer ID build shows an `Authority=Developer ID Application: ...` line and `spctl` says `accepted`. An ad-hoc build shows `Signature=adhoc`.

## Linux

The `.deb` is not signed. Check it by its SHA256 below.

## How a release is made

- Windows builds are made by the project owner on their own computer from the private source.
- Linux and macOS builds are made from the same source on the owner's own computers or by a build agent in the owner's own cloud workspace. A build agent has no signing keys: its macOS builds are ad-hoc signed.
- For a release, the macOS app from that build is signed with the owner's Developer ID, notarized and stapled on the owner's own Mac, and packed there into the `.dmg` that is published. The certificate and the notary sign-in stay in that Mac's keychain. The SHA256 published with the release is that of this signed `.dmg`.
- The owner approves each release before its files are put on the [Releases page](https://github.com/ai4coo/EliteIntelBridge/releases).
- Signing keys and passwords stay on the owner's build computers and are never stored in a repository.

## Checking a download

In PowerShell:

```
Get-FileHash .\EliteIntelBridge-Setup-<version>-win-x64-msi.zip -Algorithm SHA256
```

Compare the result with the line for that file in `SHA256SUMS` on the release page. On Linux use `sha256sum <file>`, on macOS `shasum -a 256 <file>`.

## Roles

- **Authors** (who write the code that is built and signed): the project owner, Take Two Partners, LLC. Currently the only maintainer.
- **Reviewers** (who review changes before they are merged into `main`): the project owner, currently the only maintainer.
- **Approvers** (who approve each signing request): the project owner, currently the only maintainer. Every release is approved by the project owner before it is started.

## Privacy

See [PRIVACY.md](PRIVACY.md).

## Reporting a problem

Open an issue at https://github.com/ai4coo/EliteIntelBridge/issues.
