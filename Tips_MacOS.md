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
set -eo pipefail

find-orphan() {
  echo "[*] Indexing installed applications..."
  
  # 1. Enumerate active application stems across primary domains
  local -a installed_apps
  installed_apps=(${(f)"$(find /Applications ~/Applications /System/Applications -maxdepth 2 -name '*.app' 2>/dev/null | sed -E 's/.*\/([^/]+)\.app$/\1/')"})

  echo "[*] Auditing ~/Library/Application Support for unmapped directories..."

  # 2. Check candidate directories
  for dir in ~/Library/"Application Support"/*(/N); do
    local folder_name="${dir:t}"
    local match_found=0

    # Skip core system directories
    if [[ "$folder_name" == "Apple" || "$folder_name" == "com.apple."* || "$folder_name" == "CrashReporter" ]]; then
      continue
    fi

    for app in "${installed_apps[@]}"; do
      if [[ "${folder_name:l}" == *"${app:l}"* ]]; then
        match_found=1
        break
      fi
    done

    if (( match_found == 0 )); then
      print -r -- "  -> Unmapped candidate: $dir"
    fi
  done
}
```
```bash
purge-orphan() {
  local target="$1"

  # Defensive boundary: reject empty strings or dangerous targets
  if [[ -z "$target" || ${#target} -lt 3 ]]; then
    print -u2 "[-] Error: Target identifier must be at least 3 characters."
    return 1
  fi

  echo "[*] Purging macOS target artifacts matching: $target"

  local target_dirs=(
    "$HOME/Library/Application Support"
    "$HOME/Library/Caches"
    "$HOME/Library/Containers"
    "$HOME/Library/Saved Application State"
    "$HOME/Library/Logs"
    "$HOME/Library/WebKit"
  )

  # 1. Purge state and cache trees
  for base in "${target_dirs[@]}"; do
    if [[ -d "$base" ]]; then
      for item in "$base"/${~target}*(N); do
        echo "  -> Removing: $item"
        rm -rf "$item"
      done
    fi
  done

  # 2. Invalidate and purge Preferences (.plist)
  local pref_dir="$HOME/Library/Preferences"
  if [[ -d "$pref_dir" ]]; then
    for plist in "$pref_dir"/${~target}*.plist(N); do
      local domain="${plist:t:r}"
      echo "  -> Evicting defaults domain: $domain"
      defaults delete "$domain" 2>/dev/null || true
      rm -f "$plist"
    done
  fi

  # 3. Synchronize preferences daemon to prevent memory-to-disk writeback
  killall cfprefsd 2>/dev/null || true

  echo "[+] Purge completed for: $target"
}
```
```bash
# 1. Find potential orphaned directories
find-orphan

# 2. Purge confirmed orphaned directories
purge-orphan "xxx"
purge-orphan "yyy"
purge-orphan "zzz"
```