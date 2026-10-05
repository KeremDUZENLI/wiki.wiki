# MacOS Fix
### MacOS Update Dismiss
```bash
defaults write com.apple.SoftwareUpdate MajorOSUserNotificationDate -date "2099-01-01 00:00:00 +0000"
```
```bash
System Settings > General > Software Update > Advanced options > Uncheck "Check for updates"
```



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



# Cleaning
### Script
```bash
cat << 'EOF' >> ~/.zshrc

# ==============================================================================
# Deterministic macOS Application Uninstaller
# ==============================================================================

uninstall-app() {
  local target="$1"
  local app_path=""

  # Guard clause: require non-empty input
  if [[ -z "$target" ]]; then
    echo "[-] Error: Application name or bundle path required." >&2
    return 1
  fi

  # 1. Resolve application bundle path
  if [[ -d "$target" && "$target" == *.app ]]; then
    app_path="$target"
  elif [[ -d "/Applications/${target}.app" ]]; then
    app_path="/Applications/${target}.app"
  elif [[ -d "$HOME/Applications/${target}.app" ]]; then
    app_path="$HOME/Applications/${target}.app"
  elif [[ -d "/System/Applications/${target}.app" ]]; then
    echo "[-] Error: Protected system applications cannot be uninstalled." >&2
    return 1
  else
    echo "[-] Error: Application bundle not found for: ${target}" >&2
    return 1
  fi

  local app_name="${app_path:t:r}"
  local bundle_id=""

  # 2. Extract CFBundleIdentifier via native PlistBuddy
  if [[ -f "${app_path}/Contents/Info.plist" ]]; then
    bundle_id=$(/usr/libexec/PlistBuddy -c "Print :CFBundleIdentifier" "${app_path}/Contents/Info.plist" 2>/dev/null)
  fi

  echo "[*] Purging target: ${app_name} [${bundle_id:-No Bundle ID}]"

  # 3. Terminate running process instances
  killall "${app_name}" 2>/dev/null || true

  # 4. Enumerate explicit target boundaries
  local -a targets=(
    "$app_path"
    "$HOME/Library/Application Support/${app_name}"
    "$HOME/Library/Caches/${app_name}"
    "$HOME/Library/Saved Application State/${app_name}.savedState"
  )

  if [[ -n "$bundle_id" ]]; then
    targets+=(
      "$HOME/Library/LaunchAgents/${bundle_id}.plist"
      "/Library/LaunchAgents/${bundle_id}.plist"
      "$HOME/Library/Application Support/${bundle_id}"
      "$HOME/Library/Caches/${bundle_id}"
      "$HOME/Library/Containers/${bundle_id}"
      "$HOME/Library/HTTPStorages/${bundle_id}"
      "$HOME/Library/Preferences/${bundle_id}.plist"
      "$HOME/Library/Saved Application State/${bundle_id}.savedState"
      "$HOME/Library/WebKit/${bundle_id}"
    )
  fi

  # 5. Remove verified artifacts
  for path in "${targets[@]}"; do
    if [[ -e "$path" ]]; then
      echo "  -> Removing: ${path}"
      rm -rf "$path"
    fi
  done

  # 6. Flush system preference daemon cache
  if [[ -n "$bundle_id" ]]; then
    defaults delete "$bundle_id" 2>/dev/null || true
    killall cfprefsd 2>/dev/null || true
  fi

  echo "[+] Purge completed successfully for: ${app_name}"
}
EOF

source ~/.zshrc
```


### Uninstall Apps
```bash
uninstall-app "Visual Studio Code"
uninstall-app "/Applications/Slack.app"
```


### Clear Package Manager
```bash
brew autoremove && brew cleanup --prune=all && rm -rf "$(brew --cache)"
```