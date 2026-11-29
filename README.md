# HYperRegedit / 3106

This archive contains the Xcode project, SwiftUI views, services, assets, patch packages, and native support files.

## Structure

- `ThreeOneOSSix/views`: SwiftUI screens and design system.
- `ThreeOneOSSix/helpers`: storage, file operations, patch packages, activation, and app services.
- `ThreeOneOSSix/Patches`: bundled patch packages.
- `ThreeOneOSSix/exploit` and `ThreeOneOSSix/kexploit`: original native support files included in the source archive.
- `ThreeOneOSSix.xcodeproj`: Xcode project.

## License activation

The app now verifies keys through the Cloudflare Worker endpoint `/api/license/mobile-verify`. Set `LicenseServerURL` in `ThreeOneOSSix/Info.plist` to the deployed Worker URL before building. The Telegram bot and all API secrets remain server-side in Cloudflare Worker secrets.

See [API_INTEGRATION.md](API_INTEGRATION.md) for deployment and integration details.

## Build

Build on macOS with Xcode: `./build_unsigned.sh`, or use the included GitHub Actions workflow. The resulting IPA must be signed using an authorized deployment method before installation.
