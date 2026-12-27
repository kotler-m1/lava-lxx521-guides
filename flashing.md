# ⚡ Flashing Custom Recovery Guide — Lava Play Ultra 5G (`lxx521`)


> ## 🚨 WARNING — READ BEFORE PROCEEDING
>
> - ❌ **Do NOT attempt this if you have never flashed a custom recovery before.** Practice on a device you are willing to risk first.
> - ⚠️ This device uses a **MediaTek (MTK) SoC** — it does NOT behave like a Snapdragon device.
> - 💀 Flashing wrong files or skipping steps **can permanently brick your device.**
> - 📵 **I am not responsible for any damage, data loss, bootloops, or bricks.** You proceed entirely at your own risk.

---

## 📋 Prerequisites

- USB Debugging enabled on your device
- ADB & Fastboot installed on your PC → [Download Platform Tools](https://developer.android.com/studio/releases/platform-tools)
- Stock `vbmeta.img`, `vbmeta_system.img`, and `vbmeta_vendor.img` from your stock firmware
- Custom `vendor_boot.img` (**OrangeFox / TWRP**) downloaded from the releases page

---

## 🔓 Step 1 — Unlock Bootloader

> 💡 If your bootloader is already unlocked, skip to Step 2.

**Enable Developer Options and OEM Unlocking:**
1. Go to **Settings → About Phone**
2. Tap **Build Number** 7 times until you see *"You are now a developer!"*
3. Go to **Settings → System → Developer Options**
4. Enable **OEM Unlocking** ✅
5. Enable **USB Debugging** ✅

**Reboot to bootloader and unlock:**
```bash
adb reboot bootloader
fastboot flashing unlock
```

On your device screen, use **Volume Up** to confirm and **Volume Down** to cancel.

> 💡 If nothing appears after running the unlock command, press **Volume Down** once within 5 seconds.  
> ⚠️ **Unlocking the bootloader will wipe all data on your device. Back up everything first.**

After unlocking, complete the initial setup, then re-enable Developer Options and USB Debugging before continuing.

---

## 🛡️ Step 2 — Disable Verified Boot (vbmeta)

```bash
fastboot flash vbmeta --disable-verity --disable-verification vbmeta.img
fastboot flash vbmeta_system --disable-verity --disable-verification vbmeta_system.img [- Not require in Custom recovery flashing.]
fastboot flash vbmeta_vendor --disable-verity --disable-verification vbmeta_vendor.img [- Not require in Custom recovery flashing.]
```

> ✅ These `.img` files are inside your extracted stock firmware folder.

---

## 💾 Step 3 — Backup All Partitions

**Always back up before flashing anything.**

Use MTK Client or SP Flash Tool to read back your partitions (especially `vendor_boot_a`, `vendor_boot_b`, `boot`, and `nvram`/`nvdata`) and store them somewhere safe.

---

## 🚀 Step 4 — Flash Custom Recovery (OrangeFox / TWRP)

Reboot to bootloader:
```bash
adb reboot bootloader
```

**Flash to the active slot (recommended):**
```bash
fastboot flash vendor_boot vendor_boot.img
fastboot reboot recovery
```

**Or flash to the inactive slot only:**
- If currently on Slot A: `fastboot flash vendor_boot_b vendor_boot.img`
- If currently on Slot B: `fastboot flash vendor_boot_a vendor_boot.img`

**Boot temporarily without flashing (test first):**
```bash
fastboot boot vendor_boot.img
```

---

## ↩️ Step 5 — Restore Stock Recovery

Rename your backed-up `vendor_boot_a.img` or `vendor_boot_b.img` to `vendor_boot_stock.img` and flash it:

```bash
adb reboot bootloader
fastboot flash vendor_boot vendor_boot_stock.img
fastboot reboot
```

For a full stock firmware restore, see [RESTORE.md](RESTORE.md).

---

## 💬 Support

If you face any issues, join the Telegram support channel:

[![Telegram](https://img.shields.io/badge/Telegram-Support%20Channel-blue?style=for-the-badge&logo=telegram)](https://t.me/lava_play_ultra)

---

<div align="center">

Made with ❤️ by kotler-m2, for the community.

</div>