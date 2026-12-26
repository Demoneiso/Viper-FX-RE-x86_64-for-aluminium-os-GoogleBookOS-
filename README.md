# ViPERFX-RE x86_64 for Aluminium OS / GoogleBookOS

Experimental x86_64 Android native audio-effect build based on [AndroidAudioMods/ViPERFX_RE](https://github.com/AndroidAudioMods/ViPERFX_RE).

## Build

GitHub Actions compiles `libv4a_re.so` with Android NDK for `x86_64` (Android API 26) and packages it as a Magisk-compatible module.

Run **Actions → Build ViPERFX-RE x86_64 → Run workflow**. The ZIP and standalone shared library are published as workflow artifacts.

## Audio effect registration

The target system's active `audio_effects.xml` must include:

```xml
<libraries>
    <library name="v4a_re" path="libv4a_re.so"/>
</libraries>
<effects>
    <effect name="v4a_standard_re" library="v4a_re" uuid="90380da3-8536-4744-a6a3-5731970e640f"/>
</effects>
```

Actual XML location and SELinux policy are device/HAL-specific. The module only overlays the x86_64 driver at `/vendor/lib64/soundfx/libv4a_re.so`; it does not blindly modify audio policy files.

## Status

Experimental. CI verifies the ELF architecture and compilation only. Runtime loading, effect registration, SELinux access, and audible DSP operation still require testing on an x86_64 Android target.

## Upstream

- Native DSP: [AndroidAudioMods/ViPERFX_RE](https://github.com/AndroidAudioMods/ViPERFX_RE)
- Original redesign: [WSTxda/ViperFX-RE-Releases](https://github.com/WSTxda/ViperFX-RE-Releases)


CI setup updated to download Android NDK directly; see Actions for build status.
