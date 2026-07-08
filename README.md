# ESP32 OpenThread RCP firmware with USB UART retry patch

Builds reproducible ESP32-C5, ESP32-C6, and ESP32-H2 OpenThread RCP firmware for Home Assistant OTBR.

## What it does
By flashing this firmware the ESP32 becomes an OpenThread RCP radio used by the Home Assistant OpenThread Border Router add-on.

## How it relates
```mermaid
flowchart LR
    subgraph IPNet["Existing IP Network"]
        LAN["Ethernet / Wi-Fi LAN"]
        HA["Home Assistant / Matter Controller"]
    end

    subgraph Host["Host System"]
        OTBR["OpenThread Border Router<br/>otbr-agent / OTBR"]
        OTCore["OpenThread Core<br/>Thread routing, IPv6, commissioning"]
    end

    subgraph HostRadioLink["Host ↔ RCP Link"]
        Spinel["Spinel protocol<br/>over UART / USB serial / SPI"]
    end

    subgraph RCP["Radio Co-Processor ESP32-C5 / ESP32-C6 / ESP32-H2"]
        Firmware["OpenThread RCP firmware<br/>for example Espressif ot_rcp"]
        MAC["Minimal 802.15.4 MAC / radio control"]
        Radio["IEEE 802.15.4 Radio"]
    end

    subgraph ThreadMesh["Thread Mesh Network"]
        T1["Thread / Matter Device"]
        T2["Thread Sensor"]
        T3["Thread Plug / Bulb"]
    end

    LAN <--> HA
    LAN <--> OTBR
    HA <--> OTBR
    OTBR <--> OTCore
    OTCore <--> Spinel
    Spinel <--> Firmware
    Firmware <--> MAC
    MAC <--> Radio
    Radio <--> T1
    Radio <--> T2
    Radio <--> T3

    classDef provided fill:#d4edda,stroke:#198754,stroke-width:3px,color:#000;
    classDef external fill:#f8f9fa,stroke:#adb5bd,color:#000;

    class Firmware provided;
    class LAN,HA,OTBR,OTCore,Spinel,ESP,MAC,Radio,T1,T2,T3 external;
```
## What you need for End to End Home Assistant
```mermaid
flowchart LR
    subgraph Existing["User must already have / install"]
        HA["Home Assistant<br/>or Linux host"]
        OTBR["OpenThread Border Router<br/>OTBR add-on / otbr-agent"]
    end

    subgraph Provided["Provided by this project"]
        FW["OpenThread RCP firmware<br/>prebuilt .bin / result.bin"]
        FlashInfo["Flash instructions<br/>and board-specific builds"]
    end

    subgraph Provide["User must provide"]
        ESP["Compatible ESP32 radio board<br/>ESP32-C5 / ESP32-C6 / ESP32-H2"]
        Cable["USB cable<br/>or UART adapter"]
        MatterDevice["At least one Matter-over-Thread device<br/>sensor / plug / bulb"]
    end

    subgraph ThreadNet["Created Thread / Matter network"]
        ThreadMesh["Thread mesh network"]
    end

    HA <--> OTBR
    OTBR <--> FW
    FW --> ESP
    ESP --- Cable
    ESP <--> ThreadMesh
    MatterDevice <--> ThreadMesh

    classDef provided fill:#d4edda,stroke:#198754,stroke-width:3px,color:#000;
    classDef provide fill:#fff3cd,stroke:#ff9800,stroke-width:3px,color:#000;
    classDef existing fill:#e7f1ff,stroke:#0d6efd,stroke-width:2px,color:#000;
    classDef network fill:#f8f9fa,stroke:#6c757d,stroke-width:2px,color:#000;

    class FW,FlashInfo provided;
    class ESP,Cable,MatterDevice provide;
    class HA,OTBR existing;
    class ThreadMesh network;
```
## What it builds

GitHub Actions builds the ESP-IDF `examples/openthread/ot_rcp` example as a matrix, applies the USB UART retry patch, and uploads a merged image for each target:

- `generic-esp32c5.bin`
- `generic-esp32c6.bin`
- `generic-esp32h2.bin`
- `xiao-esp32c6-external-antenna.bin`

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

## Patch 

Patch source: Home Assistant Community post [#74](https://community.home-assistant.io/t/make-your-own-thread-border-router-for-just-5/962780/74), where the issue is described as USB UART sends intermittently failing and the proposed workaround is retrying until success.

The patch is stored at:

```text
patches/0001-openthread-usb-uart-retry-send.patch
```
# Credits

- Information about the firmware, instructions and patch: [Make your own Thread Border Router for just $5](https://community.home-assistant.io/t/make-your-own-thread-border-router-for-just-5/962780)
- Docs: [openthread.io ESP Thread Border Router](https://openthread.io/guides/border-router/espressif-esp32)