Realme Note 50 – Pixel 9 Model Spoof

A lightweight, reversible Magisk module that changes selected Android system properties to display a Pixel 9-style device identity on the Realme Note 50 (RMX3834).

Features

- Spoofs selected model, brand and manufacturer properties.
- Changes selected device and build identifiers.
- Applies changes at boot using "resetprop".
- Backs up original properties before making changes.
- Includes a restoration script to revert the changes.

Requirements

- Realme Note 50 (RMX3834)
- Magisk with root access
- Android device with "resetprop" support

Installation

1. Download the Magisk module ZIP.
2. Open Magisk and flash the ZIP.
3. Reboot your device.

Restore Original Properties

Run as root:

su
sh /data/adb/modules/realme_note_50_pixel9_model_spoof/revert.sh
reboot

Disclaimer

This project only changes selected Android system properties. It does not install Pixel firmware, change the hardware, or turn the device into a Google Pixel.

Some spoofed identifiers may be inconsistent and could affect app compatibility. Use at your own risk.

Author

Amos Kimunya

GitHub: "@amoskim318" (https://github.com/amoskim318)

License

MIT License
