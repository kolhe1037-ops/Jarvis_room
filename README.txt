JARVIS ROOM PWA - first BLE prototype

Files:
- index.html: app interface and BLE/voice logic
- manifest.webmanifest: installable app metadata
- sw.js: basic offline cache

IMPORTANT:
1. The app must be served from HTTPS for Web Bluetooth. Opening index.html directly from Downloads usually will not allow BLE.
2. On Android, use a current Chrome browser and grant Bluetooth/Nearby devices permissions.
3. The app connects to device name JARVIS-ROOM using the UUIDs supplied by the user.
4. Commands sent by this prototype:
   FAN_ON / FAN_OFF
   SPOT_ON / SPOT_OFF
   WHITE_ON / WHITE_OFF
   LIGHT4_ON / LIGHT4_OFF
   STUDY_MODE
   ALL_ON
   ALL_OFF
5. The user's current ESP32 sketch only prints received commands. It does not switch GPIO pins yet. Update ESP32 firmware to parse these exact command strings before expecting relays to operate.
6. Voice recognition is provided by browser speech recognition and may require an online speech service depending on the phone/browser. BLE device control itself does not need Wi-Fi once the page is loaded.
7. Do not connect mains wiring while testing. Test command handling with low-voltage indicators first; use a qualified adult/electrician for mains relay wiring.
