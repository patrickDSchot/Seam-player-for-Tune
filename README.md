# Seam-player-for-Tune
Seam player for Tune on RPI5 all hifi HATs included
What it is

The Seam Player is a Raspberry Pi 5 that becomes a complete music player in one install: a Tune zone (via the open-source OAAT endpoint tune-bridge) feeding a DAC bit-perfect, a Bluetooth receiver so any phone can send music straight to the same DAC, a rotary encoder for volume/mute/home, and a touchscreen interface for everything, including Wi-Fi setup. One script does all of it; no manual package juggling.

I put this together for my own system and it has survived several reinstalls, so I am sharing the script and this manual. Everything runs on the Pi itself; the only thing it needs from your network is the address of your Tune server.

Hardware you need





Raspberry Pi 5 (2 GB is plenty), official power supply



An I2S DAC HAT mounted on the GPIO header. The default is the Audiophonics I-Sabre ES9038Q2M; HiFiBerry, Allo, IQaudIO and JustBoom boards are supported by name, and other HATs can be selected by overlay name (see the install step).



A microSD card with Raspberry Pi OS Lite 64-bit (Bookworm or Trixie both work)



Optional: any HDMI touchscreen (I use an old ELO with USB touch) and a rotary encoder

How it fits together





tune-bridge (from the renesenses/oaat project) is compiled on the Pi and runs as a service. It registers on the network over mDNS and appears in Tune as a zone called Seam Player. It passes the untouched stream to the DAC, so the sample rate and bit depth you see in Tune are what the DAC plays.



Bluetooth runs through bluez-alsa: pair a phone, press play, and the music goes to the DAC. The phone does not need Tune.



The screen is a small web interface served on port 8000, shown fullscreen in a kiosk browser. It talks to the DAC, to Bluetooth, to NetworkManager, and reads what tune-bridge is playing.



The encoder turns for volume, a short push mutes, a long push jumps back to the home screen.

Everything is a systemd service, so it all comes up by itself after a power cut.

Install, step by step





Flash the SD card with Raspberry Pi OS Lite 64-bit using the Raspberry Pi Imager. In Imager's settings, set a hostname (for example seamplayer), enable SSH, and set your Wi-Fi credentials if you will not use a cable.



Mount the DAC on the GPIO header and connect the Pi to your network.



Log in over SSH and download the installer (hosting the script as a GitHub gist makes this one line):

curl -L -o install.sh "https://gist.githubusercontent.com/patrickDSchot/a68810550c7bf0c6dbe379fd85caabf8/raw/4dc379c90bd759eab9d6550f0eb3370b95e904e5/gistfile1.txt"





Run it as root, telling it where your Tune server is:

sudo TUNE_URL=http://<your-server-ip>:8888 bash install.sh

For a HiFiBerry DAC+ instead of the Audiophonics, add DAC=hifiberry:

sudo DAC=hifiberry TUNE_URL=http://<your-server-ip>:8888 bash install.sh

The installer picks the right device-tree overlay and ALSA volume control per board. Supported shortcuts: DAC=audiophonics (default, I-Sabre ES9038Q2M), DAC=hifiberry (DAC+ series), DAC=allo-boss, DAC=allo-piano, DAC=iqaudio (IQaudIO Pi-DAC+) and DAC=justboom. The HiFiBerry, Allo, IQaudIO and JustBoom boards are all PCM512x-based and use the same "Playback" hardware volume control. For any other HAT, pass its overlay name directly, for example DAC=hifiberry-digi for a Digi+; OVERLAY= and VOLUME_CONTROL= can override both individually.

The script installs the packages, compiles tune-bridge (this is the long part, expect 10 to 20 minutes on a Pi 5), sets up the services, and enables them. When it says it is done, reboot once:

sudo reboot





In Tune, the zone Seam Player appears in the zone list. Pick it and play. If it does not appear immediately, restart the endpoint (sudo systemctl restart oaat-endpoint) and, if it is still shy, restart the Tune server once: an endpoint that comes up at the same moment as the server can be missed by discovery.

That is the whole install. The rest of this post is what the parts do and what to check when something misbehaves.

The touchscreen UI

Open http://<pi-address>:8000 in any browser to see it without a screen attached. On the Pi it shows fullscreen automatically.





Home shows a now-playing card (title, artist, album, cover art, stream format such as PCM 24/192, and VU-style meters that follow the playing state), three tiles (Tune, Bluetooth, Network) and a volume bar.



Tune opens your Tune server's web interface right on the screen, so you can browse the library and control playback from the player itself.



Bluetooth shows connected phones and a Make discoverable button for pairing.



Network lists nearby Wi-Fi networks with signal strength; tapping one opens an on-screen keyboard for the password, so a screen and no keyboard is enough to move the player to a new network.

The Tune server address is stored in /opt/seam-player/player.py (TUNE_URL at the top); change it there and restart with sudo systemctl restart seam-player.

Rotary encoder

Wiring: common pins to GND, CLK to GPIO 17, DT to GPIO 27, push to GPIO 22. Turn changes the DAC's hardware volume in 2% steps, a short push toggles mute, a long push (0.7 s) returns the screen to the home view from wherever it is.

Bluetooth

The Pi advertises itself as Seam Player. Pair from the phone's Bluetooth settings, then just press play in any app: the audio plays through the DAC. The receiver service is bluealsa-aplay; its status is shown in the Bluetooth tab.

Remote access and updating





The endpoint's own status page is bound to localhost on the Pi by design. To see it from your PC, use an SSH tunnel: ssh -L 9741:localhost:9741 pi@<pi-address> and then open http://localhost:9741 in the PC's browser.



The screen UI is reachable directly at http://<pi-address>:8000.



To update later, edit the script if you like and simply run the installer again: it skips work that is already current, stops the endpoint service before replacing the binary, and restarts everything.

Troubleshooting





Install aborts with "Unable to locate package raspberrypi-kernel-headers": that is Raspberry Pi OS Trixie, where the package is named differently. The current script tries linux-headers-rpi-2712 first and falls back to the Bookworm name, so make sure you have the latest version of the script.



"Permission denied" writing Cargo.lock during the build: the source tree ended up owned by root. Run sudo chown -R $USER:$USER /opt/oaat and run the installer again.



"Text file busy" when copying the binary: the running endpoint holds the file. sudo systemctl stop oaat-endpoint, run the installer again (the current script does this itself).



Zone visible but cannot be selected, or never appears: make sure the endpoint is running (systemctl status oaat-endpoint) and that mDNS is not filtered between Pi and server. Restarting the endpoint, then the Tune server, fixes discovery in practice.



Screen shows a login prompt or stays black: the kiosk service is not running. Check systemctl status seam-kiosk. Older versions of the script started the kiosk on the graphical target, which Pi OS Lite never reaches, and used the wrong Chromium binary name; the current script fixes both. Reboot once after the first install.



The screen flashes black, or the picture keeps resizing small and big: I chased this for a long time (power, cables, the monitor, USB ground loops) and it turned out to be the kiosk service forcing Chromium onto a fixed GPU render node (--render-node-override=/dev/dri/renderD128) while the cage compositor displays through a different device. Leave the render node alone: the current script lets Chromium pick its own and the screen is rock solid, with the GPU still doing the compositing. If your service file has the flag, delete it, then sudo systemctl daemon-reload && sudo systemctl restart seam-kiosk.



A mouse pointer sits motionless in the middle of the screen: some touchscreens (my old ELO does this) expose a second USB interface that reports itself as a mouse, and the cage compositor then shows a cursor that never moves. The installer installs a udev rule that makes libinput ignore any interface named *Mouse, which removes the arrow and leaves the touchscreen alone. If you ever want to plug in a real mouse to debug, remove /etc/udev/rules.d/99-seam-touchscreen-nomouse.rules first and reboot.



The web UI on port 8000 does not answer: check systemctl status seam-player and ss -tlnp | grep 8000. Older versions of the UI backend could wedge under polling; the current one uses a threaded server with caching. The kiosk also waits for the backend before starting the browser now, so it can no longer show an error page at boot.

Files





Installer script: one file, runs on the Pi: gistfile1.txt — download it to the player with the curl command in the install steps.



The Tune Bridge endpoint this installer builds and installs comes from the open-source OAAT project: https://github.com/renesenses/oaat



DAC notes: the default is the Audiophonics I-Sabre ES9038Q2M (overlay i-sabre-q2m, ALSA control "Digital"). HiFiBerry DAC+, Allo Boss, Allo Piano, IQaudIO Pi-DAC+ and JustBoom DAC are all PCM512x-based and use the "Playback" control; pick them with DAC=hifiberry, DAC=allo-boss, DAC=allo-piano, DAC=iqaudio or DAC=justboom. Any other board: pass its dtoverlay name as DAC=<name> and, if needed, override OVERLAY and VOLUME_CONTROL directly.

If you build one of these, I would like to hear how it went.
