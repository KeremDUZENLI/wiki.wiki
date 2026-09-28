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
brew cleanup -s
brew cleanup --prune=all
brew autoremove
```
```
rm -rf "$(brew --cache)"
```