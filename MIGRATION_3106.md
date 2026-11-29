# 3105 → 3106 migration

This copy changes the app/project identity and new patch package filename extension to `3106`.

## Changed

- Renamed the Xcode project and source directory to `ThreeOneOSSix`.
- Renamed the shared scheme to `3106`.
- Changed the bundle identifier to `com.athregedit.3106`.
- Renamed bundled patch resources from `.3105` to `.3106`.
- Updated UI/localization/build references to 3106.
- Updated the default e-sign script input filename.

## Compatibility

- New package exports use `.3106`.
- Existing `.3105` packages remain importable.
- The package’s internal `3105PATCH` magic and AAD strings were intentionally preserved so existing encrypted packages remain readable.
- Both `threeoneossix://` and the legacy `threeoneosfive://` import schemes are accepted.

## Validation

Static validation passed for the plist, Xcode paths, shared scheme, bundled package headers, and dual-extension import logic. An actual archive/sign/build still requires macOS with Xcode and the iPhoneOS SDK.
