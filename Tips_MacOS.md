# Uninstall
```bash
#!/bin/bash

# 1. Stop background auto-start triggers (prevents the app from waking back up)
rm -f ~/Library/LaunchAgents/com.developer.XXX.plist
rm -f ~/Library/LaunchDaemons/com.developer.XXX.plist

# 2. Force-terminate all active running instances of the app
killall "XXX" 2>/dev/null

# 3. Permanently delete the core application file
rm -rf "/Applications/XXX.app"

# 4. Wipe user data, configurations, and login details
rm -rf ~/Library/Application\ Support/com.developer.XXX
rm -rf ~/Library/Application\ Support/XXX

# 5. Purge the app preferences and window states
rm -f ~/Library/Preferences/com.developer.XXX.plist
rm -rf ~/Library/Saved\ Application\ State/com.developer.XXX.savedState

# 6. Clear out temporary cache and log files
rm -rf ~/Library/Caches/com.developer.XXX
rm -rf ~/Library/Caches/XXX
rm -rf ~/Library/Logs/DiagnosticReports/XXX*
```



# Clean Packages
### Purge Packages
```bash
brew cleanup -s
brew autoremove
```
```
rm -rf "$(brew --cache)"
```

### Purge Leftovers
```bash
#!/usr/bin/env bash
set -e

# macOS hidden directories where app remnants and caches live
dirs=(~/Library/Preferences ~/Library/Caches ~/Library/Application\ Support ~/Library/Saved\ Application\ State)

echo "Scanning for orphaned app directories on Mac..."
echo

# Get a lowercase list of all valid apps on your Mac to compare against
installed_apps=$(ls /Applications ~/Applications 2>/dev/null | tr '[:upper:]' '[:lower:]')

for base in "${dirs[@]}"; do
  if [ ! -d "$base" ]; then continue; fi
  echo "Checking $base:"
  
  # Loop through items inside the Library directory
  for item in "$base"/*; do
    [ -e "$item" ] || continue
    name=$(basename "$item")
    
    # Clean up standard macOS naming strings like "com.developer.appname" or "appname"
    clean_name=$(echo "$name" | sed -E 's/^com\.[^.]+\.//g' | tr '[:upper:]' '[:lower:]' | sed 's/\.plist//g' | sed 's/\.savedstate//g')

    # If the folder name does not match any current app in /Applications, it's an orphan
    if ! echo "$installed_apps" | grep -q "$clean_name"; then
      # Exclude essential native Apple ecosystem directories from being flagged
      if [[ ! "$name" =~ ^(com\.apple|Apple|ProtectedCloudStorage|MobileSync|CrashReporter|Knowledge|CloudDocs|AddressBook)$ ]]; then
        printf "  → Orphan Found: %s\n" "$item"
      fi
    fi
  done
  echo
done
```
```bash
rm -rf "~/Library/Application Support/appname"
```