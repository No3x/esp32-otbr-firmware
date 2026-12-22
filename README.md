# ESP32 OpenThread RCP firmware

> **Experimental USB stability branch.** These builds pin ESP-IDF v6.0.1 and apply a backport of Espressif's USB connection-monitor fix plus a local OpenThread USB transport patch. Builds have passed CI. Long-term hardware stability has not yet been verified. Use the images from this branch for testing and keep a known-good firmware image available for rollback.

Builds reproducible ESP32-C5, ESP32-C6, and ESP32-H2 OpenThread RCP firmware for Home Assistant OTBR.

By flashing this firmware the ESP32 becomes an OpenThread RCP radio used by the Home Assistant OpenThread Border Router add-on.

## What it builds

GitHub Actions builds the ESP-IDF `examples/openthread/ot_rcp` example by chip, applies the experimental USB patches, and uploads a merged image for each target:

- `generic-esp32c5.bin`
- `generic-esp32c6.bin`
- `generic-esp32h2.bin`
- `xiao-esp32c6-external-antenna.bin`
- `xiao-esp32c6-internal-antenna.bin`

For XIAO ESP32-C6, both antenna builds enable the RF switch with GPIO3 LOW. The internal build sets GPIO14 LOW for the ceramic antenna, and the external build sets GPIO14 HIGH for the U.FL connector. The generic build leaves these pins unconfigured.

Each artifact also includes the component images used to make the merged binary:

- `bootloader.bin`
- `partition-table.bin`
- `esp_ot_rcp.bin`
- `esp_ot_rcp.bin.md5`
- `idf-commit.txt`

## Releases

Pushing a version tag that starts with `v`, such as `v1.0.0`, builds all firmware variants and publishes a GitHub Release. The release includes the merged firmware images, component images for each board, ESP-IDF commit records, and `SHA256SUMS.txt` checksums.

## Flash

Download the firmware image for your board from the latest GitHub Release or workflow artifact, then flash the merged `.bin` with a browser-based tool such as [ESPHome Web](https://web.esphome.io/), or unzip the artifact and use `esptool`:

```bash
pip install esptool
esptool.py --chip auto write-flash 0x0 generic-esp32c6.bin
```

After flashing, configure Home Assistant OTBR with the serial device, preferably:

```text
/dev/serial/by-id/...
```

Disable hardware flow control.

## Version pinning

The workflow pins:

- ESP-IDF ref in `.github/workflows/build.yml`
- Ubuntu runner image
- Python version

## Experimental USB patches

This branch replaces the unbounded write retry with two patches:

- `patches/0002-esp-idf-usb-connection-monitor.patch` backports the [Espressif connection-monitor fix](https://github.com/espressif/esp-idf/commit/3c68628dcbdca3f0c5be863adf27df10e6f25d44) for C5, C6 and H2.
- `patches/0003-openthread-usb-transport.patch` adapts the [community proposal](https://community.home-assistant.io/t/make-your-own-thread-border-router-for-just-5/962780/105) to v6.0.1. It queues USB writes directly with a timeout, increases the TX buffer to at least 2048 bytes and treats USB read EIO as transient.

## When the ESP-IDF beta becomes stable

The connection-monitor fix is present in v6.2-beta1 and the current release/v6.0 branch. Espressif also added [larger RCP USB buffers](https://github.com/espressif/esp-idf/commit/fb093e5867370251c1285714abc537663ca48133) on master. Check the actual stable tag before removing patches.

1. Review the stable release notes and source for the connection-monitor fix, RCP USB buffer sizing, and USB write and read behavior. Check [issue #18490](https://github.com/espressif/esp-idf/issues/18490) and [issue #19343](https://github.com/espressif/esp-idf/issues/19343) for follow-up fixes.
2. On a new branch, pin `IDF_REF` to the stable tag. Remove each local patch only if the stable source provides the corresponding fix. Keep any still-needed changes and update the patch application and this README.
3. Run `git apply --check` for remaining patches against that tag. Build all five images and verify the XIAO antenna settings, USB configuration and merged images.
4. Flash a test device and compare against the known-good image. Run sustained OTBR traffic and monitor for `RESET_FAULT`, HDLC parse errors, lost responses and reconnect failures for 24 to 72 hours. Test C5, C6 and H2 where hardware is available.
5. Keep the previous firmware and Thread credentials backed up for rollback. Once builds and hardware tests pass, open a PR, merge it and publish a versioned release.

# Credits

- Information about the firmware, instructions and patch: [Make your own Thread Border Router for just $5](https://community.home-assistant.io/t/make-your-own-thread-border-router-for-just-5/962780)
- Docs: [openthread.io ESP Thread Border Router](https://openthread.io/guides/border-router/espressif-esp32)