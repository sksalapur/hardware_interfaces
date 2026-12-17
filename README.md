# `hardware/interfaces` — VoltageOS 17 Fork (`camellia`)

Forked from [VoltageOS/hardware_interfaces](https://github.com/VoltageOS/hardware_interfaces) (`17`) for Xiaomi `camellia` (MT6833).

## Changes on `voltage-17`

- `1d8358242e` — `camellia: apply sensors_multihal_vendor_type`: Applies [cristidclxvi/android_device_xiaomi_camellia](https://github.com/cristidclxvi/android_device_xiaomi_camellia) `patches/sensors_multihal_vendor_type.patch`, relaxing the `CHECK_GE(..., DEVICE_PRIVATE_BASE)` aborts in `convert.cpp` and `ConvertUtils.cpp` so Xiaomi's vendor sensor type `75` does not crash `system_server` (`SensorService`) or `android.hardware.sensors-service.xiaomi-multihal`.

## Credits

- **[AOSP](https://android.googlesource.com/platform/hardware/interfaces)** & **[VoltageOS](https://github.com/VoltageOS)** — Base AIDL/MultiHAL sensor interfaces.
- **[cristidclxvi](https://github.com/cristidclxvi)** — `sensors_multihal_vendor_type.patch` diagnosis & fix.
- **[sksalapur](https://github.com/sksalapur)** — VoltageOS 17 (`voltage-17`) integration.
