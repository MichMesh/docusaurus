---
sidebar_label: OTA Updating
---
# OTA Firmware Updates for MeshCore

MeshCore repeaters, room servers and companions can be updated **over the air (OTA)**, without plugging them into a computer. That's handy for a repeater that's already up on a mast or a roof. How you do it depends on the chip in your device:

- **nRF52 devices** (RAK4631, Heltec T114, Seeed XIAO and similar) update over **Bluetooth** with Nordic's DFU app.
- **ESP32 devices** (Heltec V3 and similar) update over **Wi-Fi** from a web browser.

These steps follow the official [MeshCore FAQ](https://docs.meshcore.io/faq/#7-other-questions). If anything here disagrees with it, the FAQ wins.

- **[Before You Start](#before-you-start)**: what you need first.
- **[Install OTAFIX](#otafix-install)**: do this first on nRF52 devices, so a failed update can be retried.
- **[Names in Update Mode](#otafix-names)**: what each board is called in the DFU app.
- **[nRF52 Devices (Bluetooth)](#nrf52)**: update with the nRF DFU phone app.
- **[Update from a Computer](#nrf52-computer)**: update an nRF52 device from a desktop, including out of phone range.
- **[ESP32 Devices (Wi-Fi)](#esp32)**: update through the device's Wi-Fi hotspot.
- **[Troubleshooting](#troubleshooting)**: when an update won't start or doesn't finish.

---

## Before You Start {#before-you-start}

- **Be close to the device.** `start ota` can be sent from anywhere you can log in to the repeater, but the update itself travels over Bluetooth or Wi-Fi, so your phone or computer has to be within range of the device. For a repeater out of phone range, an nRF52 device can be [updated from a computer](#nrf52-computer) with a directional antenna.
- **You need admin access** to the repeater or room server. You'll log in to it from the MeshCore app with its admin password.
- **Companions need firmware v1.15 or later** to be updated over the air.
- **nRF52 devices: install the OTAFIX bootloader first.** If an OTA update fails, OTAFIX falls back to update mode so you can try again instead of recovering over USB. [Install OTAFIX](#otafix-install) shows how.
- Plug your phone in or make sure it has plenty of battery, and keep it **awake** during the update: updates can take a few minutes.

---

## Protect Against Failed Updates (nRF52) {#otafix}

The [OTAFIX bootloader](https://github.com/oltaco/Adafruit_nRF52_Bootloader_OTAFIX) makes OTA updates on nRF52 devices more fault tolerant. If the device finds its firmware is invalid after an update, it falls back to OTA update mode so you can flash it again over the air. The MeshCore FAQ strongly recommends it.

Supported boards, from the [OTAFIX README](https://github.com/oltaco/Adafruit_nRF52_Bootloader_OTAFIX#boards-supported) (OTAFIX 2.3):

- Elecrow ThinkNode M1
- Elecrow ThinkNode M3
- Elecrow ThinkNode M6
- Heltec T096
- Heltec T1
- Heltec T114 / HT-nRF5262
- LilyGO T-Echo
- Minewsemi MX25LE01
- Nologo ProMicro NRF52840 (aka SuperMini NRF52840)
- RAK 4631
- RAK 3401 (1-watt)
- RAK WisMesh Tag
- Seeed Studio SenseCAP Card Tracker T1000-E
- Seeed SenseCAP Solar Node P1
- Seeed Studio Wio Tracker L1
- Seeed Studio XIAO nRF52840 BLE
- Seeed Studio XIAO nRF52840 BLE SENSE

Check the [OTAFIX page](https://github.com/oltaco/Adafruit_nRF52_Bootloader_OTAFIX) for the latest list. The MeshCore blog has more on [the OTAFIX bootloader](https://blog.meshcore.io/2026/04/06/otafix-bootloader) and [nRF OTA updates](https://blog.meshcore.io/2026/04/02/nrf-ota-update).

### Install OTAFIX {#otafix-install}

Installing OTAFIX is a one-time job done over USB.

1. From the [OTAFIX releases](https://github.com/oltaco/Adafruit_nRF52_Bootloader_OTAFIX/releases), download the UF2 file for your board. It's the one whose name starts with `update-`.
2. Plug the device into your computer and double-press its reset button, within half a second. It shows up as a USB drive.
3. Copy the UF2 file onto that drive to install it.
4. **Check that it worked:** double-press reset again to bring back the USB drive, and open `INFO_UF2.TXT` on it. The first line shows the bootloader version, and it should include `OTAFIX`, for example `UF2 Bootloader 0.9.2-OTAFIX2.3-BP1.4`. If it doesn't, the old bootloader is still installed: try again with the UF2 file for your exact board. Press reset once to leave USB mode.
5. **Companion devices only:** if the device runs MeshCore companion firmware, erase it afterwards with the [MeshCore web flasher](https://flasher.meshcore.io/), which picks the right erase file for your board, then flash the companion firmware again. Other erase files miss part of the device's storage.

Once OTAFIX is on, a device with no working firmware waits in OTA update mode instead of showing up as a USB drive. To get the USB drive back, double-press reset.

**Try your first OTA update within reach.** Before the device goes up a mast or onto a roof, do one OTA update while you can still get to it. If something goes wrong, you can plug it in and fix it over USB instead of climbing back up.

:::note XIAO nRF52840 BLE: check for the Sense bootloader
Many XIAO nRF52840 BLE boards ship with the **Sense** version of the bootloader. If yours has it, install the **SENSE** variant of OTAFIX when you update the bootloader over USB (UF2). To check, double-press reset to mount the board as a USB drive and open `INFO_UF2.TXT`. If it shows `Board-ID: nRF52840-SeeedXiaoSense-v1`, use the SENSE variant.
:::

### Names in Update Mode {#otafix-names}

With OTAFIX, a device whose bootloader is waiting for an update, for example after a failed one, shows up under its own name instead of the generic `AdaDFU`:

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
| RAK 3401 (1-watt) | `3401_DFU` |
| RAK 4631 | `4631_DFU` |
| RAK WisMesh Tag | `RTAG_DFU` |
| Seeed SenseCAP Card Tracker T1000-E | `T1KE_DFU` |
| Seeed SenseCAP Solar Node P1 | `SCAP_DFU` |
| Seeed Wio Tracker L1 | `WTL1_DFU` |
| Seeed XIAO nRF52840 BLE / BLE SENSE | `XIAO_DFU` |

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
2. Select the device you want to update. After `start ota`, it usually shows up as the board name plus `_OTA`, like `RAK4631_OTA` or `ProMicro_OTA`. A device already waiting in OTAFIX's update mode, such as after a failed update, shows its [update-mode name](#otafix-names) instead, like `4631_DFU`. If it isn't in the list, run `start ota` on it again. If it still isn't found, enable **Force Scanning** in the DFU app.
3. Tap **Upload**.
4. Wait for the update to finish. It can take a few minutes, and the device reboots when it's done.

### If the Upload Fails

- Toggle Bluetooth off and on on your phone. If that doesn't help, reboot your phone.
- Keep failing at the **Enabling Bootloader** step? Forget the device in your phone's Bluetooth settings and pair it again through the DFU app.

### Update from a Computer {#nrf52-computer}

Instead of the phone app, you can send the update from a Windows, macOS or Linux computer with [nrf_dfu_py](https://github.com/recrof/nrf_dfu_py), a desktop version of Nordic's DFU tool. It's handy when the device is out of your phone's Bluetooth range. For example, you can reach a repeater up on a tower from the ground by giving the computer a USB Bluetooth adapter with an external antenna connector and a directional antenna such as a yagi, aimed at the repeater.

You still put the device in OTA mode with `start ota` from the MeshCore app, which works over the mesh from anywhere. Only the upload needs the Bluetooth link.

**Install.** Download the ready-made app for your computer from the [nrf_dfu_py releases](https://github.com/recrof/nrf_dfu_py/releases). On Linux, make it executable first, e.g. `chmod +x NordicDFU-Linux-x64`. Or, with Python 3.9 or later, download the repository and run `pip install bleak`.

**Update with the app:**

1. Click **Browse ZIP** and select the firmware ZIP from the [web flasher](https://flasher.meshcore.io/).
2. Leave **Force Scan** on and **High MTU** off. **PRN** defaults to `8`.
3. Run `start ota` on the device, then click **Scan Devices**. Devices are listed strongest signal first.
4. Select your device and click **Start Update**. Progress shows in the **Log** window.

**Or from the command line,** which can keep scanning until the device appears:

```bash path=null start=null
python dfu_cli.py --wait --scan <firmware.zip> <device_name>
```

`<device_name>` is the name the device shows in update mode, like `RAK4631_OTA`. You can list more than one name, or a Bluetooth address, and it updates the first one it finds.

**If it fails:** on a long or weak link, lower the packet setting with `--prn 4` or even `--prn 1`, which is slower but more reliable. A `Timeout waiting for response to Op Code 0x1` error means the device needs more time to start: add `--delay 0.6` or higher. Leave High MTU off, and on Linux make sure your user is in the `bluetooth` group.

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

## Troubleshooting {#troubleshooting}

- **Device not showing up in the DFU app?** Run `start ota` again, then enable **Force Scanning**.
- **Update interrupted?** On an nRF52 device with OTAFIX, the device falls back to OTA mode, so run the DFU upload again. Without OTAFIX, or on ESP32, you may need to reflash it over USB with the [web flasher](https://flasher.meshcore.io/).
- **After updating a repeater,** reconnect and run `ver` to confirm the new version, then `clock` to check the time. See [Repeater Setup](./03-Repeater-Setup.md#step-10-verify) for the full check.
