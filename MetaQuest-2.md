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



# ADB
### Connect
##### USB
```bash
adb devices
```
```bash
ID="$(adb devices | grep "device$" | grep -v ":" | head -n 1 | cut -f1)"
```
```bash
adb -s "$ID" shell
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

##### WIFI Reconnect
```bash
adb connect 172.22.204.xxx:5555
adb connect 172.22.204.yyy:5555
```


### Details
```bash
ID="xxxxxxxxxxxxxx"
```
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


### Push APK
##### Single
```bash
ID="xxxxxxxxxxxxxx"
```
```bash
APK="Zelemer-Panorama-HMD.apk"
```
```bash
adb -s "$ID" install -r "$APK"
```

##### Multiple
```bash
APK="Zelemer-Panorama-HMD.apk"
for ID in $(adb devices | grep "5555" | cut -f1); do
    echo "Deploying to $ID"
    adb -s "$ID" install -r "$APK" &
done
wait
echo "All wireless deployments complete."
```


### Connection Error
##### Background Process
```bash
adb kill-server
if (Get-Service OVRService -ErrorAction SilentlyContinue | Where-Object {$_.Status -eq 'Running'}) {
    Stop-Service OVRService -Force
}
Get-Process OVRServer_x64, adb -ErrorAction SilentlyContinue | Stop-Process -Force -ErrorAction SilentlyContinue
```

##### Reset Connection
```bash
$devs = Get-CimInstance Win32_PnPEntity -Filter "Name LIKE '%Reality Labs%'"
if ($devs) {
    foreach ($dev in $devs) { Invoke-CimMethod -InputObject $dev -MethodName Disable }
    Start-Sleep -Seconds 2
    foreach ($dev in $devs) { Invoke-CimMethod -InputObject $dev -MethodName Enable }
    Write-Host "Reality Labs interfaces successfully restarted." -ForegroundColor Green
} else {
    Write-Host "Device not detected. Plug in Headset 2 first." -ForegroundColor Yellow
}
```


##### 1. Terminate hung runtime processes
```bash
adb kill-server
Get-Process OVRServer_x64, adb -ErrorAction SilentlyContinue | Stop-Process -Force -ErrorAction SilentlyContinue
```

##### 2. Cycle the parent USB 3.0 Root Hubs (clears physical transceiver freeze)
```bash
$hubs = Get-CimInstance Win32_PnPEntity | Where-Object { $_.Name -like "*USB Root Hub (USB 3.0)*" }
if ($hubs) {
    foreach ($hub in $hubs) {
        Invoke-CimMethod -InputObject $hub -MethodName Disable | Out-Null
    }
    Start-Sleep -Seconds 2
    foreach ($hub in $hubs) {
        Invoke-CimMethod -InputObject $hub -MethodName Enable | Out-Null
    }
    Write-Host "USB 3.0 Root Hubs successfully cycled." -ForegroundColor Green
}
```

##### 3. Force Windows PnP manager to execute a hardware bus rescan
```bash
pnputil /scan-devices | Out-Null
Start-Sleep -Seconds 2

# 4. Relaunch Meta runtime daemon and ADB server
if ((Get-Service OVRService -ErrorAction SilentlyContinue).Status -ne 'Running') {
    Start-Service OVRService
} else {
    Restart-Service OVRService -Force
}
adb start-server
```

##### 5. Output active enumerated endpoints
```bash
adb devices
```