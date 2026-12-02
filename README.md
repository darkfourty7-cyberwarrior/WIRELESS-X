WIRELESS X — HACKER 47

A compiled ADB controller for Termux.

Requirements

- Android phone with Termux
- ADB platform-tools
- A device you own or have permission to control
- For wireless use, enable Developer options → Wireless debugging on the target device

Download and setup

1. Open this repository on GitHub.
2. Choose Code → Download ZIP.
3. Extract the downloaded ZIP.
4. Copy the complete "wireless_x.dist" folder into Termux's private home directory.
5. Open Termux and run:

cd "$HOME/wireless_x.dist"
chmod +x wireless_x.bin
./wireless_x.bin

Keep every file and subfolder inside "wireless_x.dist" together.

How to use the menu

1. Launch the program using the commands above.
2. The menu shows numbered actions.
3. Enter the number for the action you want, then press Enter.
4. Follow the prompts displayed by the program.
5. Use the menu's Back or Exit option to return or quit.

Connect using Wireless debugging

1. On the target phone, open Developer options and enable Wireless debugging.
2. Select the program's Wireless Pair option.
3. Enter the target phone's IP address and pairing port.
4. Enter the pairing code shown on the target phone.
5. Select Wireless Connect and enter the IP address and connection port.
6. If the connection status does not update, use Refresh/Detect.

The pairing port and connection port may be different. Both phones should normally be connected to the same Wi-Fi network.

Connect using USB

1. Enable USB debugging on the target phone.
2. Connect the phones using a suitable USB data cable and OTG adapter.
3. Approve the ADB authorization prompt on the target phone.
4. Choose USB Connect/Detect in the program.

USB control requires the controller phone to support USB host/OTG.

Important notes

- Use this tool only on devices you own or have permission to manage.
- Some actions may be restricted by Android or the device manufacturer.
- This tool cannot bypass a device's PIN, password, pattern, or biometric lock.
- This build was compiled for Termux/Android and may not work on every device or architecture.

Made by HACKER 47
