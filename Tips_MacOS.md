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
```bash
cat << 'EOF' >> ~/.zshrc

# ==============================================================================
# Application Lifecycle & State Management
# ==============================================================================

uninstall-app() {
  local app_name="$1"
  if [[ -z "$app_name" || ${#app_name} -lt 3 ]]; then
    print -u2 "[-] Error: Provide a specific application name (minimum 3 characters)."
    return 1
  fi

  print "[*] Locating artifacts for: ${app_name}"
  local -a targets_to_delete launch_agents

  # 1. Locate application bundles
  for app in /Applications/${app_name}*.app(N) "$HOME"/Applications/${app_name}*.app(N); do
    targets_to_delete+=("$app")
  done

  # 2. Locate configuration, container, cache, and state trees
  local search_roots=(
    "$HOME/Library/Application Support/${app_name}"
    "$HOME/Library/Application Support/com.${app_name}"*
    "$HOME/Library/Caches/${app_name}"
    "$HOME/Library/Caches/com.${app_name}"*
    "$HOME/Library/Containers/com.${app_name}"*
    "$HOME/Library/Saved Application State/${app_name}"*.savedState
    "$HOME/Library/Saved Application State/com.${app_name}"*.savedState
    "$HOME/Library/Logs/${app_name}"
    "$HOME/Library/Logs/com.${app_name}"*
    "$HOME/Library/Preferences/${app_name}.plist"
    "$HOME/Library/Preferences/com.${app_name}"*.plist
  )

  for root in "${search_roots[@]}"; do
    for match in ${~root}(N); do
      targets_to_delete+=("$match")
    done
  done

  # 3. Detect matching LaunchAgents
  for agent in "$HOME/Library/LaunchAgents"/*${app_name}*.plist(N); do
    launch_agents+=("$agent")
    targets_to_delete+=("$agent")
  done

  if (( ${#targets_to_delete[@]} == 0 )); then
    print "[-] No matching files or directories found for: ${app_name}"
    return 0
  fi

  # 4. Display staged deletion manifest
  print "\n[!] The following paths are staged for permanent deletion:"
  for path in "${targets_to_delete[@]}"; do
    print "  -> ${path}"
  done

  print ""
  read -q "REPLY?Execute permanent deletion of these files? (y/N): "
  print ""

  if [[ ! "$REPLY" =~ ^[Yy]$ ]]; then
    print "[-] Aborted. No changes were made."
    return 0
  fi

  # 5. Stop processes, unload agents, and delete
  for agent in "${launch_agents[@]}"; do
    launchctl bootout "gui/$(id -u)" "$agent" 2>/dev/null || true
  done
  killall "${app_name}" 2>/dev/null || true

  for item in "${targets_to_delete[@]}"; do
    rm -rf "$item"
  done

  defaults delete "$app_name" 2>/dev/null || true
  killall cfprefsd 2>/dev/null || true
  print "[+] Uninstallation successfully completed for: ${app_name}"
}

find-orphan() {
  print "[*] Indexing installed applications..."
  local -a installed_apps
  installed_apps=(${(f)"$(find /Applications ~/Applications /System/Applications -maxdepth 2 -name '*.app' 2>/dev/null | sed -E 's/.*\/([^/]+)\.app$/\1/')"})

  print "[*] Auditing ~/Library/Application Support for unmapped directories..."
  for dir in ~/Library/"Application Support"/*(/N); do
    local folder_name="${dir:t}"
    local match_found=0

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

purge-orphan() {
  local target="$1"
  if [[ -z "$target" || ${#target} -lt 3 ]]; then
    print -u2 "[-] Error: Target identifier must be at least 3 characters."
    return 1
  fi

  print "[*] Staging artifacts matching target: ${target}"
  local -a targets_to_delete

  local target_dirs=(
    "$HOME/Library/Application Support/${target}"
    "$HOME/Library/Application Support/com.${target}"*
    "$HOME/Library/Caches/${target}"
    "$HOME/Library/Caches/com.${target}"*
    "$HOME/Library/Containers/com.${target}"*
    "$HOME/Library/Containers/${target}"
    "$HOME/Library/Saved Application State/${target}"*.savedState
    "$HOME/Library/Saved Application State/com.${target}"*.savedState
    "$HOME/Library/Logs/${target}"
    "$HOME/Library/Logs/com.${target}"*
    "$HOME/Library/WebKit/${target}"
    "$HOME/Library/WebKit/com.${target}"*
  )

  for root in "${target_dirs[@]}"; do
    for match in ${~root}(N); do
      targets_to_delete+=("$match")
    done
  done

  local pref_dir="$HOME/Library/Preferences"
  local -a pref_matches
  if [[ -d "$pref_dir" ]]; then
    for plist in "$pref_dir"/${target}.plist(N) "$pref_dir"/com.${target}*.plist(N); do
      targets_to_delete+=("$plist")
      pref_matches+=("${plist:t:r}")
    done
  fi

  if (( ${#targets_to_delete[@]} == 0 )); then
    print "[-] No residual artifacts found matching: ${target}"
    return 0
  fi

  print "\n[!] The following residual paths are staged for permanent deletion:"
  for path in "${targets_to_delete[@]}"; do
    print "  -> ${path}"
  done

  print ""
  read -q "REPLY?Permanently remove these residual items? (y/N): "
  print ""

  if [[ ! "$REPLY" =~ ^[Yy]$ ]]; then
    print "[-] Aborted. No items were removed."
    return 0
  fi

  for item in "${targets_to_delete[@]}"; do
    print "  -> Removing: $item"
    rm -rf "$item"
  done

  for domain in "${pref_matches[@]}"; do
    defaults delete "$domain" 2>/dev/null || true
  done

  killall cfprefsd 2>/dev/null || true
  print "[+] Purge completed for: $target"
}
EOF

source ~/.zshrc
```
```bash
# 1. Uninstall Apps
uninstall-app "xxx"

# 2. Find Potential Leftover Directories
find-orphan

# 3. Clean Leftover
purge-orphan "yyy"

# 4. Clear Package Manager Build Files and Downloads
brew autoremove && brew cleanup --prune=all && rm -rf "$(brew --cache)"
```