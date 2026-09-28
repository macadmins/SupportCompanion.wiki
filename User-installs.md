# User installs

New in 3.0.0. Lets a standard user install applications you have allowlisted, without an
administrator password and without being elevated.

The point is that nobody types an administrator password any more for routine software. It is not a
way to hand out root: the helper decides what may be installed, from an allowlist only you can write.

## Turning it on

```xml
<key>EnableUserInstalls</key>
<true/>
```

Profile-only, and read by both the app and the helper. The app's copy decides whether to bother
staging a file the user opened; the helper's decides whether anything is installed. They can
disagree, and the helper wins.

`AllowedInstallers` must come from `/Library/Managed Preferences` — see [[Configuration]]. An empty
or missing allowlist means nothing is allowed.

## What the user does

Two routes in:

- **Open an installer.** Right-click a `.pkg` or `.dmg` in Finder and choose **Install with Support
  Companion**. The item is declared in the app's `Info.plist` and shown or hidden through the same
  mechanism System Settings uses, controlled by `ShowInstallerServiceMenuItem`.
- **The catalog.** Set `ShowInstallerServiceMenuItem` to `false` and the Finder item disappears while
  the feature keeps working, so the only route is the software catalog inside the app.

What then happens:

1. The file is staged and handed to the helper, which assesses it against the allowlist.
2. If it matches, the user gets an **Install** button. Facts about the installer — its name, version,
   signing team, whether it is notarized, its certificate hash — are shown so the decision is
   visible.
3. If it does not match, they are told why, in your terms, and offered whatever `UserInstallFallback`
   allows.
4. If the same application is in your own catalog, the app says so and points at it — the Apps page
   for Fleet, Managed Software Center for Munki, and so on. Matching is deliberately strict: an exact
   bundle identifier decides on its own, otherwise names must match with versions and punctuation
   removed. "Firefox 156.0.dmg" is Firefox; "Firefox" is not "Firefox Developer Edition". Sending
   somebody to install the wrong application is worse than saying nothing.

Nothing about this makes a Mac worse than it was: when the feature is off, or the file is not
allowlisted and the fallback is `installer`, the file opens in Installer.app exactly as a double-click
always did.

### Authentication

`RequireAuthenticationForInstalls` defaults to `true`, and the user authenticates **as themselves**,
not as an administrator. Turning it off means an unlocked, unattended Mac is enough to install
anything on the allowlist.

### Fallbacks

| `UserInstallFallback` | What a non-allowlisted installer offers |
| --- | --- |
| `installer` (default) | Hand the file to Installer.app or Finder, exactly as a double-click would without this app. |
| `elevate` | Offer the [[Admin elevation]] flow instead. |
| `none` | Offer nothing. |

The user is told the file was refused whatever the fallback is. Handing it quietly to Installer.app
leaves somebody who cannot type an administrator password staring at a prompt, with the real reason
in a log only root can read.

## Writing the allowlist

Two ways to match. **Strict** pins one exact build by digest and survives no update. **Signature**
matches what a Developer ID team signs, and keeps working across versions.

```xml
<key>AllowedInstallers</key>
<array>
    <dict>
        <key>Name</key>
        <string>Zoom</string>
        <key>TeamID</key>
        <string>BJ4HAAB9B3</string>
        <key>PackageIdentifier</key>
        <string>us.zoom.pkg.videomeeting</string>
        <key>RequireNotarized</key>
        <true/>
        <key>AllowScripts</key>
        <false/>
        <key>AllowedPayloadPrefixes</key>
        <array>
            <string>/Applications/zoom.us.app</string>
        </array>
    </dict>
</array>
```

Every field is in [[Preference reference]]. The ones that matter most:

- **`AllowScripts`, off by default.** A scriptless package whose payload lands in `/Applications` is
  a file copy. One with a postinstall script is arbitrary code as root on every future build the
  vendor signs. Leave it off unless the vendor gives you no choice.
- **`AllowedPayloadPrefixes`.** Bounds where an installer may write. Without it an allowlisted package
  is free to drop a LaunchDaemon while installing the app you actually approved. Enumerating paths is
  work, which is why it is not required — but it is what limits the damage of a loosely written entry.
- **`AllowAnyIdentifier`.** Accepts everything a team signs, forever. That is a vendor allowlist, not
  an app allowlist. It has its own key so it cannot be reached by leaving `PackageIdentifier` out by
  mistake.
- **`MinimumVersion`.** Stops a signed but known-vulnerable older build being installed instead.

Entries that cannot decide anything are dropped and logged rather than treated as permissive — a
half-written entry is a mistake, and the safe reading of a mistake is that nothing was allowed. An
entry with no `SHA256` needs a `TeamID`, and a `TeamID` needs one of `PackageIdentifier`,
`BundleIdentifier` or `AllowAnyIdentifier`.

### Destinations that always need naming

A short list of paths is refused even when the entry otherwise matches, unless
`AllowedPayloadPrefixes` names them or `AllowUnrestrictedPayload` is set:

| Path | Why |
| --- | --- |
| `/Library/Managed Preferences`, `/Library/Preferences` | Where this app's own policy is read from. |
| `/var/db/com.github.macadmins.SupportCompanion` | The helper's elevation state and deadlines. |
| `/Library/PrivilegedHelperTools` | The helper itself. |
| `/Library/Security`, `/Library/ScriptingAdditions` | Authorization plugins and code loaded into other apps. |
| `/var/db/dslocal` | Local accounts — writing here is how an administrator account appears out of nothing. |
| `/etc/sudoers`, `/etc/sudoers.d`, `/etc/pam.d`, `/etc/ssh` | Becoming root directly, or standing in front of authentication. |
| `/var/root` | root's own home. |

This list is deliberately short, and it is **not** a general hardening list. A package that installs
a launch daemon or drops a command in `/usr/local/bin` is allowed by default, because that is what
Docker, a VPN client and most developer tooling *are* — refusing them would mean the feature did not
work for much real software, and the answer administrators would reach for is
`AllowUnrestrictedPayload` on every entry, which is worse than never having checked. What is left is
a different kind of thing: not software doing something privileged, but software taking over the
thing that decides what software may do.

If you want the stricter posture, name prefixes on the entry. That is opting in to tight, rather
than opting out of unusable.

### Packages with more than one component

A distribution package installs everything inside it, so **every** component identifier has to be
covered, not just one. Accepting a package because one component was named would let the others in
unexamined — which is how an approved application arrives with a LaunchDaemon nobody asked about.
List them all under `PackageIdentifier`:

```xml
<key>PackageIdentifier</key>
<array>
    <string>us.zoom.pkg.videomeeting</string>
    <string>us.zoom.pkg.audiodevice</string>
</array>
```

