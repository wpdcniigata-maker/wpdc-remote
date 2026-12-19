# WPDC PC Support macOS test (v01)

This branch is based on the completed customer Windows v07 branch, not the management client.
The main window is 400 × 560 logical pixels, settings 850 × 650, and the existing settings UI PIN is retained.
The Mac customer edition requires local click approval at the normal incoming login path, irrespective of saved password-only settings. The connection manager must not start hidden.

## CI artifacts
- WPDC-PC-Support-macOS-Intel.dmg (x86_64)
- WPDC-PC-Support-macOS-Apple-Silicon.dmg (arm64; deployment target macOS 12.3)
- Each artifact includes a SHA-256 checksum. The CI checks the icon, architecture, ad-hoc code signature and DMG integrity.

The supplied original white-and-blue WPDC support icon is converted to the native AppIcon.icns for the Finder/Dock and to a Flutter PNG asset for connection-manager UI.

## Test before distributing to customers
1. Test on a real Intel Mac and Apple Silicon Mac. Install into Applications if needed.
2. Grant the app the necessary Screen Recording (or Screen & System Audio Recording), Accessibility, and Input Monitoring permissions via macOS System Settings when requested. Restart the app after granting when requested. Do not disable system-wide security protections.
3. Confirm the ID and network status; configure the existing WPDC ID/relay server and public key in the settings if not already configured.
4. Start a remote session from an authorized WPDC operator (Windows or Mac). Confirm the customer sees a consent prompt and that remote viewing/control is not possible before approval.
5. Reject a connection and confirm no access. Accept a new connection and test input and screen. End the session; reconnect and confirm the fresh prompt.
6. Verify Finder/Dock/connection manager icon, settings PIN prompt, and standard window sizes.

This is an ad-hoc signed test build, not a Developer ID signed/notarized customer release. The internal bundle filename, executable, bundle identifier and underlying service/configuration identity remain RustDesk-compatible in v01. Do not install alongside the management edition or an existing RustDesk installation without checking identity/configuration conflicts. The UI settings PIN is not an OS-level authentication boundary.
