<div align="center">

# IronLauncher

**A renamed fork of [LeviLauncher for Android](https://github.com/LiteLDev/LeviLauncher-Android) by LeviMC, based on [LeviLauncherAndroid-Extra](https://github.com/sharath-5br2r/LeviLauncherAnroid-Extra) by sharath-5br2r**

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache%2020-blue.svg?style=flat-square)](https://www.apache.org/licenses/LICENSE-2.0)
[![Android](https://img.shields.io/badge/Android-9.0%2B-green?style=flat-square&logo=android)](https://www.android.com/)

</div>

---

## About

IronLauncher is a modified fork of [LeviLauncher for Android](https://github.com/LiteLDev/LeviLauncher-Android), the Android version maintained by the LeviMC team, itself based on the [LeviLauncherAndroid-Extra](https://github.com/sharath-5br2r/LeviLauncherAnroid-Extra) fork by sharath-5br2r. The Windows version is developed at [LiteLDev/LeviLauncher](https://github.com/LiteLDev/LeviLauncher).

### Changes in IronLauncher

- App name changed to **IronLauncher** across all languages and build variants.
- Application ID changed to `dev.iron.app`.
- Namespace and Java/Kotlin packages remain `org.levimc.launcher` because the native code
  (`libpreloader.so`, `libinbuiltmods*.so`, `libmemoryeditor.so`, `libloghook.so`, `libleviworld.so`)
  refers to those classes by name.
- GitHub Actions build workflow replaced: no hourly cron, upstream sync, force push or cleanup jobs;
  builds `assembleArm64Debug` on push/workflow_dispatch and uploads the APK as an artifact.
- Removed the hardcoded CurseForge API key from `build.gradle`; it is now read from the optional
  `CURSEFORGE_API_KEY` environment variable / secret (or `curseforge.api_key` in `local.properties`).
- Launch diagnostics: launch traces and install logs are written to the launcher's `crash_logs`
  folder (`launch_<session>.log` and `import_<instance>.log`) and launch failures are shown on
  screen after returning to the launcher.
- Restored the bundled gxcore bootstrap call in `GamePackageManager` and stopped hardcoding
  `com.mojang.minecraftpe` as the package name of imported APK instances.

### Modifications inherited from LeviLauncherAndroid-Extra

- Removed Google Play store verification requirement
- Removed package name lock (imported MC APKs are no longer limited to `com.mojang.minecraftpe`)
- Restored memory editor feature
- Removed forced version isolation for custom versions
- CurseForge API integration for mod discovery

### Original Project and Credits

This project is based on LeviLauncher for Android by the [LeviMC team](https://github.com/LiteLDev) and on the LeviLauncherAndroid-Extra fork by [sharath-5br2r](https://github.com/sharath-5br2r). All original credits and copyright belong to the LeviMC team, sharath-5br2r and their contributors.

---

## License

This project is licensed under the Apache License 2.0 - see the [LICENSE](LICENSE) file for details.

This is a derivative work of LeviLauncher for Android, which is also licensed under Apache 2.0, and of LeviLauncherAndroid-Extra. In accordance with the license terms:

- The original copyright notice and license are retained
- Changes made in this fork are documented above
- This notice is included in the distribution

**Original Copyright:** LeviMC Team
**Fork Copyright:** sharath-5br2r and IronLauncher contributors

---

## Disclaimer

This software is provided "as is", without warranty of any kind. The authors and contributors of the original LeviLauncher for Android project are not responsible for any issues arising from this fork. Use at your own risk and in accordance with Minecraft's terms of service.

---

## Original Projects

- LeviLauncher for Android: [https://github.com/LiteLDev/LeviLauncher-Android](https://github.com/LiteLDev/LeviLauncher-Android)
- LeviLauncherAndroid-Extra: [https://github.com/sharath-5br2r/LeviLauncherAnroid-Extra](https://github.com/sharath-5br2r/LeviLauncherAnroid-Extra)
