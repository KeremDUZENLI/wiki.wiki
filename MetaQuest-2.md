# DRIVERS
### Oculus ADB Drivers
##### Download
```bash
developer.oculus.com/downloads/package/oculus-adb-drivers/
```

##### Install
```bash
android_winusb.inf
```


### SDK Platform-Tools
##### Download
```bash
developer.android.com/tools/releases/platform-tools
```

##### Extract
```bash
C:\platform-tools
```

##### Environment Variables
```bash
Environment Variables > User variables > Path > New : C:\platform-tools
```


### Oculus-Driver
##### Run
```bash
C:\Program Files\Meta Horizon\Support\oculus-drivers\oculus-driver.exe
```



# SOFTWARES
### Meta Horizon Link
##### Download
```bash
https://www.meta.com/quest/setup/
```

##### Settings
```bash
Settings > General > Unknown sources : On
```


### Meta Quest Developer Hub
##### Download
```bash
https://developers.meta.com/vr/downloads/package/oculus-developer-hub-win/
```



# VSC Cline
### Linux
```bash
{
  "mcpServers": {
    "unity-mcp": {
      "command": "/home/<YourLinuxUsername>/.unity/relay/relay_linux",
      "args": ["--mcp"]
    }
  }
}
```


### MacOS
```bash
{
  "mcpServers": {
    "unity-mcp": {
      "command": "/Users/<YourMacUsername>/.unity/relay/relay_mac_arm64.app/Contents/MacOS/relay_mac_arm64",
      "args": ["--mcp"]
    }
  }
}
```


### Windows
```bash
{
  "mcpServers": {
    "unity-mcp": {
      "command": "C:\\Users\\krmdznl\\.unity\\relay\\relay_win.exe",
      "args": ["--mcp"]
    }
  }
}
```



# WEBGL
### Local
```bash
python -m http.server 8000
```


### GitHub
```bash
rm -rf .git && \
touch .nojekyll && \
git init && \
git checkout -B WebGL && \
git config core.packedGitLimit 512m && \
git config core.packedGitWindowSize 512m && \
git add . && \
git commit -m "build: Zelemer-Portal | Zelemer-Panorama-WEB | Zelemer-Interactive-WEB" && \
git remote add origin git@github.com:KeremDUZENLI/unity-sketchup-vr-zelemer.git && \
git push -u origin WebGL --force && \
rm -rf .git
```



# ADB
### Connect
##### USB
```bash
adb devices
```
```bash
ID="$(adb devices | grep "device$" | grep -v ":" | head -n 1 | cut -f1)"
```

##### WIFI
```bash
adb -s "$ID" tcpip 5555
```
```bash
IP="$(adb -s "$ID" shell ip route | awk '{print $9}')"
ID="${IP}:5555"
```
```bash
adb connect "$ID"
```

##### Reconnect WIFI
```bash
adb connect 172.22.204.xxx:5555
adb connect 172.22.204.yyy:5555
```
```bash
adb connect 192.168.137.10:5555
adb connect 192.168.137.20:5555
```

##### Show Details
```bash
echo "=== TARGET: $ID ==="

echo "=== HARDWARE & SERIAL IDENTITY =="
adb -s "$ID" shell getprop | grep -E "ro.product.model|ro.product.device|ro.serialno|ro.boot.hardware"

echo -e "\n=== META FIRMWARE & OS BUILD (DEEP PROFILE) =="
adb -s "$ID" shell getprop | grep -E "ro.build.version.release|ro.build.display.id|ro.build.version.incremental|ro.build.id|ro.build.version.sdk"

echo -e "\n=== META OS FLAVOR & PROVISIONING =="
adb -s "$ID" shell getprop | grep -E "ro.oculus|ro.quest|ro.build.type|ro.build.tags"

echo -e "\n=== BATTERY & THERMAL STATUS =="
adb -s "$ID" shell dumpsys battery
```

##### Connection Error
```powershell
# 1. Kill ADB processes
taskkill /F /IM adb.exe 2>$null
Stop-Service OVRService -Force -ErrorAction SilentlyContinue
Get-Process OVRServer_x64, OculusClient, Client, adb, "Meta Quest Developer Hub" -ErrorAction SilentlyContinue | Stop-Process -Force

# 2. Remove dead descriptor nodes from registry cache
Get-PnpDevice | Where-Object { $_.InstanceId -like "*VID_0000*" } | ForEach-Object {
    pnputil /remove-device "$($_.InstanceId)" | Out-Null
}

# 3. Disable and re-enable the Intel USB 3.20 PCI controller
$pciCtrl = "PCI\VEN_8086&DEV_43ED&SUBSYS_11471D05&REV_11\3&11583659&0&A0"
pnputil /disable-device "$pciCtrl" | Out-Null
Start-Sleep -Seconds 2
pnputil /enable-device "$pciCtrl" | Out-Null

# 4. Restart UCM-UCSI Type-C ACPI subsystem
pnputil /restart-device "ACPI\USBC000\0" | Out-Null

# 5. Scan hardware changes
pnputil /scan-devices | Out-Null
Write-Host "USB-C Subsystem refreshed" -ForegroundColor Green
```


### APK Deploy
##### Single
```bash
ID="xxxxxxxxxxxxxx"
```
```bash
APK="XXX"
```
```bash
adb -s "$ID" install -r "$APK"
```

##### Multiple
```bash
for APK in *.apk; do
    echo "--- Deploying $APK ---"
    for ID in $(adb devices | grep "5555" | cut -f1); do
        (
            if adb -s "$ID" install -r -d "$APK" > /dev/null 2>&1; then
                echo "$ID success"
            else
                echo "$ID failed"
            fi
        ) &
    done
    wait
done

echo "FINISHED"
```



# SCRCPY
### IPs
```bash
H1="192.168.137.10:5555"
H2="192.168.137.20:5555"
```


### Connect
```bash
adb connect "$H1"
adb connect "$H2"
```


### DPI
```bash
adb -s "$H1" shell wm density reset
adb -s "$H2" shell wm density reset
```


### Guardian Boundary
```bash
adb -s "$H1" shell setprop debug.oculus.guardian_pause 1
adb -s "$H2" shell setprop debug.oculus.guardian_pause 1
```


### Proximity Sensor
```bash
adb -s "$H1" shell am broadcast -a com.oculus.vrpowermanager.prox_close > /dev/null 2>&1
adb -s "$H2" shell am broadcast -a com.oculus.vrpowermanager.prox_close > /dev/null 2>&1
```


### Recenter
```bash
adb -s "$H1" shell input keyevent KEYCODE_M
adb -s "$H2" shell input keyevent KEYCODE_M
```


### ScreenShots
```bash
MSYS_NO_PATHCONV=1 adb -s "$H1" pull /sdcard/Oculus/Screenshots/. "$(cygpath -w "$HOME/Desktop/ss")"
```


### Screen Mirroring
```bash
scrcpy -s "$H1" \
  --port 27183:27186 \
  --window-title "MetaQuest2_1 ($H1)" \
  --crop 1600:900:2017:510 \
  --max-size 1600 \
  --video-bit-rate 25M \
  --max-fps 60 \
  --no-audio &

scrcpy -s "$H2" \
  --port 27187:27190 \
  --window-title "MetaQuest2_2 ($H2)" \
  --crop 1600:900:2017:510 \
  --max-size 1600 \
  --video-bit-rate 25M \
  --max-fps 60 \
  --no-audio &

wait
```