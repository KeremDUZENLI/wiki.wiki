# Drivers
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


### Verify
##### Link
```bash
adb devices
```

##### Details
```bash
echo "=== HARDWARE IDENTITY =="
adb shell getprop | grep -E "ro.product.model|ro.product.device|ro.serialno"

echo -e "\n=== OS & FIRMWARE BUILD =="
adb shell getprop | grep -E "ro.build.version.release|ro.build.display.id|ro.build.version.incremental"

echo -e "\n=== BATTERY & THERMAL STATUS =="
adb shell dumpsys battery
```