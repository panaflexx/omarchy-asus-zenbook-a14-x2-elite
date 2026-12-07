# omarchy-asus-zenbook-a14-x2-elite

ASUS Zenbook A14 X2 (UX3407NA, Glymur): working via device-tree boot entry

BIOS UX3407NA.315 · omarchy-dev 4.6.0.r8803 · linux-omarchy 7.3.6-26

The default install boots this laptop in ACPI mode, where the built-in keyboard and touchpad, Wi-Fi, audio and battery readout don't work. You need a USB keyboard even for the LUKS prompt. Booting with the upstream qcom/glymur-asus-zenbook-a14-ux3407na.dtb makes almost everything work. I build a separate UKI and Limine entry for it, so the default entry stays untouched.

Works: built-in keyboard (including at the LUKS prompt), touchpad, eDP + Adreno X2 / Hyprland, Wi-Fi (ath12k qcc2072), audio, battery/charger, Bluetooth, USB, NVMe + LUKS. Suspend: s2idle.

What it took:
- linux-firmware-qcom. Without the gen80100 GPU firmware, Hyprland crash-loops.
- cma=128M@0-4G. The DT puts the CMA pool above 4 GB, and ath12k then fails with qmi failed to respond fw mem req.
- ASUS-signed ADSP/CDSP firmware for audio and battery. I copied it from Windows; asus-zenbook-a14-x2-firmware now ships it.
- clk_ignore_unused pd_ignore_unused regulator_ignore_unused. Otherwise the late cleanup can turn off the panel.
- A patched DTB that disables two nodes:
  - displayport-controller@af64000: its USB controller is disabled, which gives a gcc_usb3_tert_phy_com_aux_clk stuck at 'off' WARNING on every boot.
  - video-codec@aa00000 (iris): it fails to probe with -12, and while unprobed it keeps rpmhpd/gcc/qnoc from running sync_state(). That held the SoC at max votes, which meant about 1.4 W drain with the lid shut and about 6.7 W idle. With it disabled, idle is about 4.5 W.
- A DT initramfs without autodetect (it gets built while booted in ACPI mode), with explicit glymur clock, pinctrl, PCIe, USB and i2c-hid modules.

Still open:
- The LUKS prompt is black, but you can type the passphrase blind on the built-in keyboard.
- iris -12.
- RTC reads 1970 until NTP syncs.
- PSCI SYSTEM_SUSPEND ("deep") is offered but the firmware returns -95, so systemd falls back to s2idle.
- The DT UKI must be rebuilt by hand after kernel updates.
