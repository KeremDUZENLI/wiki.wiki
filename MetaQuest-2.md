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
### Check
##### USB
```bash
adb devices | grep "device$" | grep -v ":"
```
```bash
ID="xxxxxxxxxxxxxx"
```
```bash
adb connect "$ID"
```

##### WIFI
```bash
adb devices | grep "device$" | grep ":"
```
```bash
ID="172.22.204.xxx:5555"
```
```bash
adb -d tcpip 5555
```
```bash
adb connect "$ID"
```


### Details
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
```bash
APK="Zelemer-Panorama-HMD.apk"
```
```bash
adb -s "$ID" install -r "$APK"
```