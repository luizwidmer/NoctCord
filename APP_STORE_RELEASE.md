# App Store builds

The Swift package remains the source of the app modules. `project.yml` defines an Xcode application wrapper for signing, archives, and App Store Connect upload. Regenerate it with XcodeGen 2.46 or later:

```sh
xcodegen generate
open NoctCord.xcodeproj
```

Use scheme **NoctCord**, choose **Any Mac**, and archive. In Organizer, use Distribute App → App Store Connect. Xcode can create the app record on the first upload. The configured team is `9MY7SXN56X`; the bundle ID remains `org.noctweave.noctcord`.

Review links use the configured Apple ID or the verified production App Store app transaction.

Keep marketing/build versions aligned in the plist and Xcode settings. Preserve the existing sandbox entitlements when distributing.

WebRTC is pinned to the M158 source revision and binary checksum. The archive post-action downloads the matching dSYMs, verifies the published SHA-256 and every embedded Mach-O UUID, and attaches the macOS symbols. To verify an archive independently before upload, use the command below. [Upstream M158 release and asset checksums](https://github.com/stasel/WebRTC/releases/expanded_assets/158.0.0)

```sh
python3 Scripts/prepare-app-store-symbols.py --archive "/path/to/Noct Cord.xcarchive"
```

The October 30, 2026 dependency review covered the previous M156 binary.
The M156 asset was uploaded on October 21. Google disclosed a critical
WebRTC use-after-free (`CVE-2026-113303`) in Chrome on October 20 and a
high-severity WebRTC out-of-bounds read (`CVE-2026-118328`) on October 27.
Applicability to the distributed M156 Apple binaries remained unresolved,
and calling remained enabled.
[M156 release assets](https://github.com/stasel/WebRTC/releases/expanded_assets/156.0.0)
[October 20 Chrome notice](https://chromereleases.googleblog.com/2026/10/stable-channel-update-for-desktop_02018666648.html)
[October 27 Chrome notice](https://chromereleases.googleblog.com/2026/10/stable-channel-update-for-desktop_0562499947.html)

M158 follow-up (2026-12-03). The upstream M158 release identifies branch
`branch-heads/8127` and source commit `fb1c41a93d92d4188f068f437d80ef2c4b50c3a9`.
Keep the applicability review open until the relevant code paths and fixes
are confirmed for the distributed iOS and macOS binaries. Record the
unresolved risk in release notes. Seek an upstream assessment or a binary
built from source containing the relevant fixes, then repeat media and
archive validation.
[Upstream M158 release notes](https://github.com/stasel/WebRTC/releases/tag/158.0.0)
