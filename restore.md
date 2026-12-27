# 🛠️ Stock ROM Restore Guide — Lava Play Ultra 5G (`lxx521`)


> ⚠️ **Use this guide if your device is stuck in a bootloop, dm-verity corruption, or any other soft-brick state.**

---

## 📥 Step 1 — Download Required Files

| File | Download Link |
|------|--------------|
| SP Flash Tool (Windows) | [spflashtools.com](https://spflashtools.com/category/windows) |
| MTK Driver | [mtkdriver.com](https://mtkdriver.com/mtk-driver-v5-2307/) |
| Device Firmware | [androidmtk.com](https://androidmtk.com/download-lava-stock-rom-firmware) → scroll down & search for **Lava Play Ultra 5G** |
| Mirror (if AndroidMTK fails) | [needrom.com](https://www.needrom.com/download/lava-play-ultra-5g-lxx521/) → log in / sign up; latest firmware is at the bottom |

> Note: Lava does not currently provide an official firmware download page. If you are not comfortable doing this yourself, visit your nearest Lava service center.

---

## 📁 Step 2 — Prepare Your Folder

Extract all three downloads into **one single folder**:

```text
📂 YourFolder
 ├── 📁 LAVA_LXX521_SW_V05_HW_V1.0_...   ← Firmware
 ├── 📁 SP_Flash_Tool_v6.2120_Win
 └── 📁 MTK-Driver-v5.2307
```
![Folder Structure](images/folder-structure.png)



---

## 🔧 Step 3 — Install MTK Driver (Windows)

1. Open the **MTK-Driver** folder
2. Run **MTK Driver Setup**
3. Follow the on-screen installation instructions

---

## ⚡ Step 4 — Configure SP Flash Tool

1. Open the **SP_Flash_Tool** folder and launch **SPFlashToolV6**

![SP Flash Tool - Empty Window](images/spflash-empty.png)


2. In the **Download-XML** section, click **Choose**
3. Navigate to your extracted firmware folder
4. Open the **`download_agent`** folder at the top and select the **`flash`** file
5. The partition list will populate automatically

![SP Flash Tool - Partitions Loaded](images/spflash-loaded.png)


---

## 🐧 SP Flash Tool on Linux

1. Download [SP Flash Tool for Linux](https://spflashtools.com/linux/sp-flash-tool-v6-2228-for-linux/)
2. Extract it into your folder
3. Open a terminal and run:
   ```bash
   sudo chmod +x SPFlashToolV6.sh
   sudo ./SPFlashToolV6.sh
   ```
4. Follow the same steps above to load `flash` from `download_agent`.

---

## ⚠️ Step 5 — Select Flash Mode

> 🚨 **CRITICAL WARNING:** Only select **`Firmware Upgrade`** or **`Download Only`** from the dropdown box.  
> **NEVER** select **`Format All + Download`** — it will **permanently erase your IMEI and NVRAM data!**

- **`Download Only`** ✅ — Use when you know which partition is corrupted (e.g., `vendor_boot`, `super`, `boot`, or `vbmeta`). Tick only the needed partition(s).
- **`Firmware Upgrade`** ✅ — Use for a full stock firmware restore.
- **`Format All + Download`** ❌ — **Never select this.**

![Firmware Upgrade Dropdown](images/firmware-upgrade-menu.png)


---

## 📲 Step 6 — Flash the Firmware

1. **Completely power off** your device
   - If stuck in a reboot loop: hold the power button and release when the screen turns **off**
2. Connect your device to the PC with the **original USB cable**
3. On successful detection, `EMMC` changes to `UFS` in SP Flash Tool and device memory info appears in the **Device Info** panel
4. Click **`Download`** or **`Firmware Upgrade`** depending on the mode selected in Step 5



5. ⏳ Wait **20–25 minutes** for the progress bar to complete. **Do NOT unplug the cable.**
6. A **"Completed & OK"** pop-up appears when done

---

## ✅ Step 7 — Final Steps

1. Disconnect the USB cable
2. Power on your device
3. Go to **Settings → System Updates** and install all available OTA updates one by one
4. After updating, perform a **factory reset** via Settings or Recovery
5. Your device is now restored and ready to use 🎉

---

## 💬 Support

If you face any issues, join the Telegram support channel:

[![Telegram](https://img.shields.io/badge/Telegram-Support%20Channel-blue?style=for-the-badge&logo=telegram)](https://t.me/lava_play_ultra)

---

<div align="center">

Made with ❤️ by kotler-m2, for the community.

</div>
