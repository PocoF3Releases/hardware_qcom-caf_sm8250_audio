# SM8250 audio

Qualcomm's audio code for phones with a Snapdragon 865 or 870, with one fix for current Android. We use it for the POCO F3 (alioth).

[Build guide](https://github.com/PocoF3Releases) · [Telegram](https://t.me/PocoF3_Updates) · [Sound notes](https://github.com/PocoF3Releases/Agents.md/blob/main/memory/dolby-audio.md)

## What it does on the phone

On the POCO F3 the main audio driver, `audio.primary.kona`, is Xiaomi's own closed file from [vendor_xiaomi_alioth](https://github.com/Synkaeon-Devices/vendor_xiaomi_alioth). It is used instead of the one built here. This repository builds the parts around it:

| Library | Job |
| --- | --- |
| `libbatterylistener` | Tells the audio driver whether the phone is charging |
| `libqcompostprocbundle`, `libvolumelistener` | Sound effects and volume on the sound chip |
| `libqcomvoiceprocessing` | Echo and noise reduction for the microphones |
| `libqcomvisualizer` | Sound data for music visualizers |

## What is different here

- **The audio driver knows again when the phone is charging.** The old code only looked for the HIDL version of Android's battery service. The POCO F3 now has the AIDL version. Ours uses that and keeps the old one as a fallback.
- **It survives a restart of the battery service.** The listener reconnects, ignores late messages from the old connection and shuts down cleanly.

You would hardly hear a difference without it. The driver would work with a wrong charging state, which it passes on to voice wake-up, and would search in vain for the old service at startup.

## Use it

This is a device repository. The Synkaeon tree already has the unchanged LineageOS version at `hardware/qcom-caf/sm8250/audio`, so ours lies next to it. Run this at the top of your source tree:

```sh
git clone -b aosp-17 https://github.com/PocoF3Releases/hardware_qcom-caf_sm8250_audio hardware/qcom-caf/sm8250-xiaomi/audio
```

`audio`, `display` and `media` belong together: clone all three. Our common device tree selects them with `QCOM_SOONG_NAMESPACE` in `BoardConfigCommon.mk`.

The listener runs only if the phone sets `vendor.audio.feature.battery_listener.enable=true`. Our common device tree does. Full steps: [organization page](https://github.com/PocoF3Releases).

## Credits

Based on [LineageOS/android_hardware_qcom_audio](https://github.com/LineageOS/android_hardware_qcom_audio), which comes from Qualcomm and The Linux Foundation. Files are under BSD-style licenses or the Apache License 2.0; see [NOTICE](NOTICE) and the header of each file.
