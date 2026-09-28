# Programs
### Brew
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```
```bash
echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zprofile
eval "$(/opt/homebrew/bin/brew shellenv)"
```
```bash
brew --version
brew doctor
```


### GIT
```bash
brew install git
```


### MacTeX
```bash
brew install --cask mactex
```


### Chrome (Downloading Files)
```bash
defaults write com.google.Chrome SafeBrowsingDeepScanningEnabled -bool false
```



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
brew autoremove
```
```bash
brew cleanup --prune=all
```
```
rm -rf "$(brew --cache)"
```


### Purge Leftovers
```bash
#!/usr/bin/env zsh
set -e

typeset -A installed_bundles

echo "[*] Indexing installed application bundle identifiers..."

# 1. Enumerate bundle identifiers from local and system application directories
for app in /Applications/*.app(N) /Applications/*/*.app(N) ~/Applications/*.app(N) /System/Applications/*.app(N); do
  local info_plist="$app/Contents/Info.plist"
  if [[ -f "$info_plist" ]]; then
    local bid
    bid=$(defaults read "$info_plist" CFBundleIdentifier 2>/dev/null || true)
    if [[ -n "$bid" ]]; then
      installed_bundles[$bid]=1
    fi
  fi
done

echo "[+] Successfully indexed ${#installed_bundles[@]} application bundle IDs."
echo "[*] Scanning ~/Library/Preferences for orphaned configurations..."

# 2. Match plist files against registered bundle IDs
for plist in ~/Library/Preferences/*.plist(N); do
  local domain="${plist:t:r}"

  # Ignore Apple core OS domains, hidden files, and system property lists
  if [[ "$domain" == com.apple.* || "$domain" == .* || "$domain" == "loginwindow" || "$domain" == "MobileMeAccounts" ]]; then
    continue
  fi

  # Check if domain exists in the indexed bundle dictionary
  if (( ! $+installed_bundles[$domain] )); then
    print -r -- "Potential orphan: $plist"
  fi
done
```