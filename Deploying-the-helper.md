# Deploying the helper

The privileged helper is what performs every operation that needs root: privileged actions,
elevation and demotion, and staging and installing allowlisted software. There are two ways to get it
onto a Mac.

## Option 1: the package (default)

Nothing to do. The app package installs the helper and loads its LaunchDaemon, as described in
[[Installation]].

This is fine for privileged actions and for [[User installs]]. It is weaker for [[Admin elevation]],
for one reason: a user who is briefly an administrator is briefly root, and root can unload a
LaunchDaemon. The process that would have demoted them can be stopped by the person it is about to
demote.

## Option 2: declarative, with `com.apple.configuration.services.background-tasks`

Requires macOS 15 or later and a supervised Mac.

Delivered this way, the helper and its launchd job live in `/var/db/ManagedConfigurationFiles`, which
the system will not let even root write to, and the job cannot be unloaded or disabled. An elevated
user cannot stop the process that will demote them.

**This is the recommended deployment wherever `EnableElevation` is used.**

### Building the assets

```bash
./DDM/make_ddm_assets.zsh /Applications/SupportCompanion.app
```

Optionally takes a task type and an output directory:

```bash
./DDM/make_ddm_assets.zsh <path to SupportCompanion.app> [TaskType] [output dir]
```

It writes three things to `./ddm-assets` (or your output directory):

| File | What it is |
| --- | --- |
| `helper.zip` | The helper executable, zipped with its signature intact (`ExecutableAssetReference`). |
| `com.github.macadmins.SupportCompanion.helper.plist` | The launchd job (`LaunchdConfigurations` → `FileAssetReference`). |
| `declarations.json` | The two asset declarations and the configuration, with hashes and sizes already filled in. |

### Deploying them

1. Host `helper.zip` and the plist over HTTPS somewhere your Macs can reach.
2. Replace every `REPLACE_WITH_HTTPS_URL` in `declarations.json` with those URLs.
3. Load the declarations into your MDM.
4. Set `SkipHelperInstall` to `true` in a **device-scoped** configuration profile, so the package
   stops installing and loading its own copy. A user-scoped profile is not readable by an installer
   script, so it has to be device-scoped.

Rebuild and re-host the assets on every app update, and bump `ServerToken` so the device picks them
up. The helper's version must match the app's.

### Notes

- Settings still come from an ordinary configuration profile. Nothing in `declarations.json` carries
  `EnforceAdminAllowlist`, `PermanentAdmins` or anything else — see [[Configuration]].
- The launchd job written by the script deliberately has no `KeepAlive`. The device kills and
  restarts the task itself when the configuration updates, and launchd relaunching it mid-update has
  been seen to fail re-registration with "Operation already in progress". `MachServices` still gives
  on-demand launch and `RunAtLoad` covers boot. The packaged LaunchDaemon does keep `KeepAlive`,
  because there nothing else would restart the helper.
