# LG V500 vendor components for LineageOS 21

The complete Mesa 23.2.1 graphics sources live in `mesa3d`. They include the V500 Freedreno memory mapping, display file descriptor and shader cache fixes. Mesa's Android makefiles use the distribution's Meson, Ninja and Python Mako packages. Install these with the usual Android build prerequisites. The build uses this tree directly and can run offline after synchronization.

The tablet portrait resource overlay aligns SetupDesign's header and content margins with the Lineage setup resources. On first boot, V500NavigationDefaults selects the standard navigation bar when the user has no saved taskbar preference. The user can subsequently enable the tablet taskbar in Settings.

The V500 sysconfig skips the setup activities for a missing SIM, biometric enrollment and TV input pairing. The language, appearance, navigation and screen-lock pages remain in the flow. The device configuration declares the secure lock screen and exposes the pattern, PIN, password and skip options. The lights HAL connects the Android brightness control to the LM3532 panel backlight.

See the [V500 checkout and build instructions](https://github.com/Mitsch79/android_local_manifests_v500/tree/lineage-21.0).
