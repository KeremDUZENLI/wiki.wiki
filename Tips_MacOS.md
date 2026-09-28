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
  local -a targets_to_delete running_processes launch_agents

  for app in /Applications/${app_name}*.app(N) "$HOME"/Applications/${app_name}*.app(N); do
    targets_to_delete+=("$app")
  done

  local search_roots=(
    "$HOME/Library/Application Support/${app_name}"
    "$HOME/Library/Application Support/"*${app_name}*
    "$HOME/Library/Caches/${app_name}"
    "$HOME/Library/Caches/"*${app_name}*
    "$HOME/Library/Containers/"*${app_name}*
    "$HOME/Library/Saved Application State/${app_name}"*.savedState
    "$HOME/Library/Logs/${app_name}"
    "$HOME/Library/Preferences/${app_name}.plist"
    "$HOME/Library/Preferences/"*${app_name}*.plist
  )

  for root in "${search_roots[@]}"; do
    for match in ${~root}(N); do
      targets_to_delete+=("$match")
    done
  done

  for agent in "$HOME/Library/LaunchAgents"/*${app_name}*.plist(N); do
    launch_agents+=("$agent")
    targets_to_delete+=("$agent")
  done

  if (( ${#targets_to_delete[@]} == 0 )); then
    print "[-] No matching files or directories found for: ${app_name}"
    return 0
  fi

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

  print "[*] Purging macOS target artifacts matching: $target"
  local target_dirs=(
    "$HOME/Library/Application Support"
    "$HOME/Library/Caches"
    "$HOME/Library/Containers"
    "$HOME/Library/Saved Application State"
    "$HOME/Library/Logs"
    "$HOME/Library/WebKit"
  )

  for base in "${target_dirs[@]}"; do
    if [[ -d "$base" ]]; then
      for item in "$base"/${~target}*(N); do
        print "  -> Removing: $item"
        rm -rf "$item"
      done
    fi
  done

  local pref_dir="$HOME/Library/Preferences"
  if [[ -d "$pref_dir" ]]; then
    for plist in "$pref_dir"/${~target}*.plist(N); do
      local domain="${plist:t:r}"
      print "  -> Evicting defaults domain: $domain"
      defaults delete "$domain" 2>/dev/null || true
      rm -f "$plist"
    done
  fi

  killall cfprefsd 2>/dev/null || true
  print "[+] Purge completed for: $target"
}
```
```bash
# Reload shell session once
source ~/.zshrc

# Option A: Full lifecycle uninstallation
uninstall-app "xxx"

# Option B: Audit residual state and purge orphans
find-orphan
purge-orphan "yyy"
```
```bash
brew autoremove && brew cleanup --prune=all && rm -rf "$(brew --cache)"
```