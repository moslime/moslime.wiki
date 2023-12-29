## First Time Setup
1. Turn on all of the trackers and pair them to your computer. You can either do this by using your distros Bluetooth manager or via `bluetoothctl`.
   - There is an experimental autopair script in the scripts/ folder. If you're on a system with systemd (ubuntu, debian, steamdeck os, etc.), you can try that to pair your trackers by running `sudo python3 autopair.py` in the scripts folder. It will also generate a moslime.json with the MAC addresses prefilled. 
2. Take note of the MAC addresses for all of your trackers. They should start with `3C:38:F4`. If you have a tracker that starts with something different, please let us know!
3. Turn off all of the trackers, then disable and re-enable Bluetooth.
4. Open `moslime.json` in your favorite text editor. In this file, just put the MAC addresses of your trackers in `addresses`. 

