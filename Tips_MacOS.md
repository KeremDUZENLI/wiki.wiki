# Preparation
### USB Installer
```bash
softwareupdate --list-full-installers   # Find the version
sudo softwareupdate --fetch-full-installer --full-installer-version 14.8.9
```
```bash
diskutil list external                  # Find the diskX
diskutil eraseDisk -noEFI JHFS+ monster GPT /dev/diskX
```
```bash
sudo /Applications/Install\ macOS\ Sonoma.app/Contents/Resources/createinstallmedia --volume /Volumes/monster
```

### Apps Installed
```bash
for app in /Applications/*.app; do echo "$(basename "$app" .app): $(defaults read "$app/Contents/Info.plist" CFBundleShortVersionString 2>/dev/null)"; done
```



# Backup & Restore
### SSH
##### Before Format
```bash
mkdir -p ~/Desktop/.ssh
cp -R ~/.ssh/ ~/Desktop/.ssh/ 2>/dev/null || true
```

##### After Format
```bash
mkdir -p ~/.ssh
cp -R /Volumes/SanDisk/BACKUP/.ssh/* ~/.ssh/
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id_rsa
chmod 644 ~/.ssh/id_rsa.pub
chmod 644 ~/.ssh/known_hosts 2>/dev/null || true
```
```bash
ssh-add --apple-use-keychain ~/.ssh/id_rsa
```



# MacOS Fix
### MacOS Update Dismiss
```bash
System Settings > General > Software Update > Apps Update checked
```
```bash
sudo defaults write /Library/Preferences/com.apple.SoftwareUpdate AutomaticCheckEnabled -bool false
sudo defaults write /Library/Preferences/com.apple.SoftwareUpdate AutomaticDownload -bool false
sudo defaults write /Library/Preferences/com.apple.SoftwareUpdate ConfigDataInstall -bool false
sudo defaults write /Library/Preferences/com.apple.SoftwareUpdate CriticalUpdateInstall -bool false
defaults write com.apple.SoftwareUpdate MajorOSUserNotificationDate -date "2099-01-01 00:00:00 +0000"
```
```bash
networksetup -setairportpower en0 off
softwareupdate -l
defaults write com.apple.systempreferences AttentionPrefBundleIDs 0
killall Dock
networksetup -setairportpower en0 on
```

### Gatekeeper Disable
```bash
sudo spctl --master-disable
```

### Terminal Fix
```bash
cat << 'EOF' >> ~/.zshrc
# ==============================================================================
# Terminal Fix
# ============================================================================== 
export HOMEBREW_NO_WARN_ON_UNSUPPORTED_OS=1
setopt interactivecomments


EOF
```
```bash
source ~/.zshrc
```

### Network
```bash
brew install --cask lulu
```

### Mouse
```bash
brew install --cask linearmouse
```



# Programs Fix
### Brew
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```
```bash
echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zprofile
echo 'export HOMEBREW_NO_ENV_HINTS=1' >> ~/.zprofile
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

### Clipboard
```bash
brew install --cask maccy
```

### MacTeX
```bash
curl -fL -C - --progress-bar -o /tmp/mactex.pkg "https://mirror.ctan.org/systems/mac/mactex/MacTeX.pkg"
```
```bash
sudo installer -pkg /tmp/mactex.pkg -target /
```
```bash
eval "$(/usr/libexec/path_helper)"
which pdflatex xelatex tlmgr
rm -f /tmp/mactex.pkg
```

### Video Player
```bash
brew install mpv
```

### Adobe Photoshop
```bash
/Applications/Adobe Photoshop 2022/Adobe Photoshop 2022.app
/Applications/Utilities/Adobe Creative Cloud Experience/CCXProcess.app
/Applications/Utilities/Adobe Sync/CoreSyncExtension/ACCFinderBundleLoader.app
/Applications/Utilities/Adobe Sync/CoreSync/Core Sync.app
/Applications/Utilities/Adobe Sync/CoreSync/Core Sync.app/Contents/Frameworks/AdobeCrashReporter.framework/Versions/A/LogTransport.app
/Applications/Utilities/Adobe Sync/CoreSync/Core Sync.app/Contents/Frameworks/AdobeCrashReporter.framework/Versions/A/AdobeCRDaemon.app
/Applications/Utilities/Adobe Sync/CoreSync/Core Sync.app/Contents/Frameworks/AdobeCrashReporter.framework/Versions/A/Adobe Crash Reporter.app
```
```bash
sudo bash -c 'cat << "EOF" >> /etc/hosts

# Adobe Licensing and Telemetry Sinkhole
0.0.0.0 ic.adobe.io
0.0.0.0 cc-api-data.adobe.com
0.0.0.0 genuine.adobe.com
0.0.0.0 prod.adobegenuine.com
0.0.0.0 vajodc.adobe.com
EOF'

sudo killall -HUP mDNSResponder
```
```bash
rm -rf "$HOME/Library/Application Support/Adobe/OOBE" 2>/dev/null || true
rm -rf "$HOME/Library/Caches/com.adobe.Photoshop" 2>/dev/null || true
```

### Visual Studio Code
```bash
Automator > Quick Action > Open Finder Items
> Workflow receives current : files or folders
> in                        : Finder
> Open with                 : Visual Studio Code
Command + S = Open with VS Code
```
```bash
open -a Automator "$HOME/Library/Services/Open with VS Code.workflow"
```

### PostgreSQL
```bash
PG_BIN=$(ls -d /Library/PostgreSQL/*/bin 2>/dev/null | tail -n 1)
if [[ -n "$PG_BIN" ]]; then
  sudo mkdir -p /etc/paths.d
  echo "$PG_BIN" | sudo tee /etc/paths.d/postgres >/dev/null
  eval "$(/usr/libexec/path_helper)"
fi
```
```bash
sudo launchctl bootout system/postgresql-16
sudo launchctl disable system/postgresql-16
```
```bash
which psql && psql --version
```

### Docker
```bash
cat << 'EOF' >> ~/.zshrc
# ==============================================================================
# Docker CLI 
# ==============================================================================            
fpath=(/Users/krmdznl/.docker/completions $fpath)
autoload -Uz compinit
(( ${+_comps[docker]} )) || compinit


EOF
```
```bash
source ~/.zshrc
```

### GitHub Desktop
```bash
brew install --cask github
```

### GoogleDrive
```bash
brew install --cask google-drive
```
```bash
ls -ld ~/Library/CloudStorage/*
```

### Chrome
##### Downloads 
```bash
defaults write com.google.Chrome SafeBrowsingDeepScanningEnabled -bool false
```

##### Background Update
```bash
launchctl bootout "gui/$(id -u)/com.google.keystone.agent" 2>/dev/null || true
launchctl bootout "gui/$(id -u)/com.google.keystone.xpcservice" 2>/dev/null || true
launchctl bootout "gui/$(id -u)/com.google.GoogleUpdater.wake" 2>/dev/null || true
rm -f ~/Library/LaunchAgents/com.google.keystone.*.plist
rm -f ~/Library/LaunchAgents/com.google.GoogleUpdater.*.plist
```
```bash
defaults write com.google.Keystone.Agent checkInterval 0
```

### Microsoft Office
##### Install
```bash
bash << 'EOF'
set -euo pipefail

echo "[*] Creating temporary workspace..."
WORK_DIR=$(mktemp -d /tmp/office_deploy.XXXXXX)
trap 'rm -rf "$WORK_DIR"' EXIT

TARGETS=(
  "Microsoft Word|https://go.microsoft.com/fwlink/?linkid=525134"
  "Microsoft Excel|https://go.microsoft.com/fwlink/?linkid=525135"
  "Microsoft PowerPoint|https://go.microsoft.com/fwlink/?linkid=525136"
  "Microsoft Teams|https://go.microsoft.com/fwlink/?linkid=2249065"
)

for target in "${TARGETS[@]}"; do
  name="${target%%|*}"
  url="${target##*|}"
  file_name="${name// /_}.pkg"
  file_path="${WORK_DIR}/${file_name}"

  echo "[*] Downloading ${name}..."
  curl -L -f -s -S -o "$file_path" "$url"

  echo "[*] Installing ${name} to /Applications..."
  sudo installer -pkg "$file_path" -target / >/dev/null
  echo "[+] ${name} deployed successfully."
done

echo "[+] All 4 applications installed. Cache purged."
EOF
```

##### Daemons Unload
```bash
# 1. Bootout active session agents and system daemons
launchctl bootout "gui/$(id -u)/com.microsoft.update.agent" 2>/dev/null || true
sudo launchctl bootout system/com.microsoft.autoupdate.helper 2>/dev/null || true
sudo launchctl bootout system/com.microsoft.office.licensingV2.helper 2>/dev/null || true

# 2. Unlink persistent plist definitions and binaries
sudo rm -f /Library/LaunchAgents/com.microsoft.update.agent.plist
sudo rm -f /Library/LaunchDaemons/com.microsoft.autoupdate.helper.plist
sudo rm -f /Library/LaunchDaemons/com.microsoft.office.licensingV2.helper.plist
sudo rm -rf "/Library/Application Support/Microsoft/MAU2.0"
```

##### Verify
```bash
# Verify application bundle targets
ls -ld /Applications/Microsoft\ *

# Verify native Apple Silicon (arm64) execution slices
file "/Applications/Microsoft Word.app/Contents/MacOS/Microsoft Word" \
     "/Applications/Microsoft Excel.app/Contents/MacOS/Microsoft Excel" \
     "/Applications/Microsoft PowerPoint.app/Contents/MacOS/Microsoft PowerPoint" \
     "/Applications/Microsoft Teams.app/Contents/MacOS/"*

# Verify zero background daemon registrations
sudo launchctl list | grep -i microsoft || true
find ~/Library/LaunchAgents /Library/LaunchAgents /Library/LaunchDaemons -name "*microsoft*" -type f 2>/dev/null || true
```



# Cleaning
### Uninstaller
```bash
cat << 'EOF' >> ~/.zshrc
# ==============================================================================
# macOS Application Uninstaller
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

  # 5. Remove verified artifacts using safe iterator
  for item in "${targets[@]}"; do
    if [[ -e "$item" ]]; then
      echo "  -> Removing: ${item}"
      /bin/rm -rf "$item"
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
```
```bash
source ~/.zshrc
```


### Uninstall Apps
```bash
uninstall-app "Visual Studio Code"
uninstall-app "/Applications/Slack.app"
```


### Clear Package Manager
```bash
brew autoremove && brew cleanup --prune=all
sudo rm -rf "$(brew --cache)"
```


### Optimize System
##### Daemon Purge
```bash
bash -c '
echo "[*] Scanning for third-party daemons..."
plists=()
while IFS= read -r line; do
  [[ -n "$line" ]] && plists+=("$line")
done < <(find ~/Library/LaunchAgents /Library/LaunchAgents /Library/LaunchDaemons -maxdepth 1 -name "*.plist" -type f ! -name "*com.apple*" 2>/dev/null)

if [[ ${#plists[@]} -eq 0 ]]; then
  echo "[+] No third-party daemons found."
  exit 0
fi

for i in "${!plists[@]}"; do
  echo "$((i+1)). ${plists[$i]}"
done

echo -n "Enter the number to purge (or 0 to cancel): "
read -r choice

if [[ "$choice" =~ ^[0-9]+$ ]] && ((choice > 0 && choice <= ${#plists[@]})); then
  target="${plists[$((choice-1))]}"
  echo "[*] Unloading and removing: $target"

  if [[ "$target" == *"/LaunchDaemons/"* ]]; then
    sudo launchctl bootout system "$target" 2>/dev/null || true
  else
    launchctl bootout "gui/$(id -u)" "$target" 2>/dev/null || sudo launchctl bootout system "$target" 2>/dev/null || true
  fi

  sudo rm -f "$target"
  echo "[+] Purge complete."
else
  echo "[-] Operation cancelled."
fi
'
```

##### Cache Flush
```bash
bash -c '
echo "[*] Purging Xcode DerivedData..."
rm -rf "$HOME/Library/Developer/Xcode/DerivedData"/* 2>/dev/null || true

echo "[*] Purging Python build caches..."
command -v pip >/dev/null 2>&1 && pip cache purge 2>/dev/null || true
find "$HOME" -maxdepth 4 -type d -name "__pycache__" -exec rm -rf {} + 2>/dev/null || true

echo "[*] Purging Go caches..."
command -v go >/dev/null 2>&1 && go clean -cache -modcache 2>/dev/null || true

if command -v docker >/dev/null 2>&1; then
  echo "[*] Pruning Docker build cache..."
  docker builder prune -f 2>/dev/null || true
  docker image prune -f 2>/dev/null || true
fi

echo "[+] Cache flush complete."
'
```