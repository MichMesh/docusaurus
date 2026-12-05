---
sidebar_label: OTA Updating
---
# OTA Firmware Updates for MeshCore

MeshCore repeaters, room servers and companions can be updated **over the air (OTA)**, without plugging them into a computer. That's handy for a repeater that's already up on a mast or a roof. How you do it depends on the chip in your device:

- **nRF52 devices** (RAK4631, Heltec T114, Seeed XIAO and similar) update over **Bluetooth** with Nordic's DFU app.
- **ESP32 devices** (Heltec V3 and similar) update over **Wi-Fi** from a web browser.

These steps follow the official [MeshCore FAQ](https://docs.meshcore.io/faq/#7-other-questions). If anything here disagrees with it, the FAQ wins.

---

## Before You Start

- **Be close to the device.** `start ota` can be sent from anywhere you can log in to the repeater, but the update itself travels over Bluetooth or Wi-Fi, so your phone or computer has to be within range of the device.
- **You need admin access** to the repeater or room server. You'll log in to it from the MeshCore app with its admin password.
- **Companions need firmware v1.15 or later** to be updated over the air.
- **nRF52 devices: install the OTAFIX bootloader first.** If an OTA update fails, OTAFIX falls back to update mode so you can try again instead of recovering over USB. See [Protect Against Failed Updates](#otafix) below.
- Plug your phone in or make sure it has plenty of battery, and keep it **awake** during the update: updates can take a few minutes.

---

## nRF52 Devices (Bluetooth) {#nrf52}

The steps are the same on Android and iOS.

### 1. Get the DFU App and the Firmware

- Install Nordic's **nRF Device Firmware Update** app: [Google Play](https://play.google.com/store/apps/details?id=no.nordicsemi.android.dfu) or [App Store](https://apps.apple.com/us/app/nrf-device-firmware-update/id1624454660). You can also search for `nrf dfu`.
- On the [MeshCore web flasher](https://flasher.meshcore.io/), download the **ZIP** version of the firmware for your device.

### 2. Put the Device in OTA Mode

From the MeshCore app, log in to the repeater you want to update with admin privileges. Go to the **Command Line** tab and run:

```bash path=null start=null
start ota
```

You should see `OK`, which means the device is now waiting for an OTA update.

### 3. Set Up the DFU App {#nrf52-dfu-settings}

Open the DFU app and tap **Settings** in the top-right corner:

- Enable **Packet receipt notifications**.
- Set **Number of Packets** to `10` for RAK or `8` for T114. `8` also works for RAK.

### 4. Upload the Firmware

1. Select the firmware ZIP you downloaded.
2. Select the device you want to update. With OTAFIX installed, it shows up under its [update-mode name](#otafix-names), like `4631_DFU`. If it isn't in the list, run `start ota` on it again. If it still isn't found, enable **Force Scanning** in the DFU app.
3. Tap **Upload**.
4. Wait for the update to finish. It can take a few minutes, and the device reboots when it's done.

### If the Upload Fails

- Toggle Bluetooth off and on on your phone. If that doesn't help, reboot your phone.
- Keep failing at the **Enabling Bootloader** step? Forget the device in your phone's Bluetooth settings and pair it again through the DFU app.

### Seeed Studio Wio Tracker L1 Pro

Once the [OTAFIX bootloader](#otafix) is on the device, you can put it in OTA mode without `start ota`: hold the button next to the D-Pad and press the reset button. Then start from [step 3](#nrf52-dfu-settings) above.

---

## ESP32 Devices (Wi-Fi) {#esp32}

### 1. Get the Firmware

On the [MeshCore web flasher](https://flasher.meshcore.io/), download the **non-merged** `.bin` for your device: the file without `merged` in its name, for example `Heltec_v3_repeater-v1.6.2-4449fd3.bin`.

### 2. Put the Device in OTA Mode

From the MeshCore app, log in to the repeater you want to update with admin privileges. Go to the **Command Line** tab and run:

```bash path=null start=null
start ota
```

You should see `OK`. The device now starts a Wi-Fi hotspot named **MeshCore OTA**.

### 3. Upload the Firmware

1. From your phone or computer, connect to the **MeshCore OTA** Wi-Fi network.
2. In a browser, go to [http://192.168.4.1/update](http://192.168.4.1/update).
3. Upload the non-merged `.bin` you downloaded.

---

## Protect Against Failed Updates (nRF52) {#otafix}

The [OTAFIX bootloader](https://github.com/oltaco/Adafruit_nRF52_Bootloader_OTAFIX) makes OTA updates on nRF52 devices more fault tolerant. If the device finds its firmware is invalid after an update, it falls back to OTA update mode so you can flash it again over the air. The MeshCore FAQ strongly recommends it.

Supported boards, combining the MeshCore FAQ and the [OTAFIX README](https://github.com/oltaco/Adafruit_nRF52_Bootloader_OTAFIX#boards-supported) (OTAFIX 2.3):

- Elecrow ThinkNode M1
- Elecrow ThinkNode M3
- Elecrow ThinkNode M6
- Heltec T096
- Heltec T1
- Heltec T114 / HT-nRF5262
- LilyGO T-Echo
- Minewsemi MX25LE01
- Nologo ProMicro NRF52840 (aka SuperMini NRF52840)
- RAK 3401
- RAK 4631
- RAK WisMesh Tag
- Seeed Studio SenseCAP Card Tracker T1000-E
- Seeed Studio SenseCAP Solar Node P1
- Seeed Studio Wio Tracker L1
- Seeed Studio XIAO nRF52840 BLE
- Seeed Studio XIAO nRF52840 BLE SENSE

:::note XIAO nRF52840 BLE: check for the Sense bootloader
Many XIAO nRF52840 BLE boards ship with the **Sense** version of the bootloader. If yours has it, install the **SENSE** variant of OTAFIX when you update the bootloader over USB (UF2). To check, double-press reset to mount the board as a USB drive and open `INFO_UF2.TXT`. If it shows `Board-ID: nRF52840-SeeedXiaoSense-v1`, use the SENSE variant.
:::

Check the [OTAFIX page](https://github.com/oltaco/Adafruit_nRF52_Bootloader_OTAFIX) for the latest list and install steps. The MeshCore blog has more on [the OTAFIX bootloader](https://blog.meshcore.io/2026/04/06/otafix-bootloader) and [nRF OTA updates](https://blog.meshcore.io/2026/04/02/nrf-ota-update).

### Names in Update Mode {#otafix-names}

With OTAFIX, a device in OTA update mode shows up in the DFU app under its own name instead of the generic `AdaDFU`:

| Board | Name in the DFU app |
| --- | --- |
| Elecrow ThinkNode M1 | `TNM1_DFU` |
| Elecrow ThinkNode M3 | `TNM3_DFU` |
| Elecrow ThinkNode M6 | `TNM6_DFU` |
| Heltec T096 | `T096_DFU` |
| Heltec T1 | `T1_DFU` |
| Heltec T114 | `T114_DFU` |
| LilyGO T-Echo | `LGTE_DFU` |
| Minewsemi MX25LE01 | `MX25_DFU` |
| ProMicro NRF52840 | `PROM_DFU` |
| RAK 3401 | `3401_DFU` |
| RAK 4631 | `4631_DFU` |
| RAK WisMesh Tag | `RTAG_DFU` |
| Seeed SenseCAP Card Tracker T1000-E | `T1KE_DFU` |
| Seeed SenseCAP Solar Node P1 | `SCAP_DFU` |
| Seeed Wio Tracker L1 | `WTL1_DFU` |
| Seeed XIAO nRF52840 BLE / BLE SENSE | `XIAO_DFU` |

---

## Troubleshooting

- **Device not showing up in the DFU app?** Run `start ota` again, then enable **Force Scanning**.
- **Update interrupted?** On an nRF52 device with OTAFIX, the device falls back to OTA mode, so run the DFU upload again. Without OTAFIX, or on ESP32, you may need to reflash it over USB with the [web flasher](https://flasher.meshcore.io/).
- **After updating a repeater,** reconnect and run `ver` to confirm the new version, then `clock` to check the time. See [Repeater Setup](./03-Repeater-Setup.md#step-10-verify) for the full check.
