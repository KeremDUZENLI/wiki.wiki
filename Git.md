# GIT INSTALL
### Windows
##### GUI
```bash
### SCREEN 1: Select Components
# [ ] Additional icons -> On the Desktop             (Unchecked)
# [X] Windows Explorer integration -> Open Git Bash  (Checked)
# [ ] Windows Explorer integration -> Open Git GUI   (Unchecked)
# [X] Git LFS (Large File Support)                   (Checked)
# [X] Associate .git* configuration files            (Checked)
# [X] Associate .sh files to be run with Bash        (Checked)
# [ ] Check daily for Git for Windows updates        (Unchecked)
# [X] Add a Git Bash Profile to Windows Terminal     (Checked)
# [X] Scalar (Git add-on for large-scale repos)      (Checked)

### SCREEN 2: Default Editor
# (*) Use the Nano editor by default                 (Selected)

# SCREEN 3: Adjusting PATH Environment
# (*) Git from the command line and also from 3rd-party software (Option 2)

# SCREEN 4: HTTPS Transport Backend
# (*) Use the native Windows Secure Channel library  (Selected)

# SCREEN 5: Line Ending Conversions
# (*) Checkout as-is, commit as-is                   (Option 3: core.autocrlf = false)

# SCREEN 6: Terminal Emulator
# (*) Use MinTTY (the default terminal of MSYS2)     (Selected)

# SCREEN 7: Default `git pull` Behavior
# (*) Merge (or Rebase depending on your workflow)   (Selected)

# SCREEN 8: Credential Helper
# (*) Git Credential Manager                         (Selected)

# SCREEN 9: Extra Options
# [X] Enable file system caching                     (Checked: core.fscache = true)
# [ ] Enable symbolic links                          (Unchecked: core.symlinks = false)
```

##### GIT Config
```bash
git config --global core.editor "nano"
git config --global http.sslBackend "schannel"
git config --global core.autocrlf "false"
git config --global core.filemode false
git config --global pull.rebase "false"
git config --global credential.helper "manager"
git config --global core.fscache true
git config --global core.symlinks false
git config --global init.defaultBranch "main"
git config --global url."git@github.com:".insteadOf "https://github.com/"

git config --global core.excludesfile ~/.gitignore_global
cat << 'EOF' > ~/.gitignore_global
__pycache__/
*.pyc
*.csproj
*.sln
*.slnx
.DS_Store
._.DS_Store
.vs/
.idea/
Thumbs.db
EOF
```


### MacOS
##### Install
```bash
brew install git 
```
```bash
brew install git-lfs
```

##### GIT Config
```bash
git config --global core.editor "nano"
git config --global core.autocrlf false
git config --global pull.rebase false
git config --global credential.helper osxkeychain
git config --global core.filemode false
git config --global core.symlinks true
git config --global init.defaultBranch main
git config --global url."git@github.com:".insteadOf "https://github.com/"

git config --global core.excludesfile ~/.gitignore_global
cat << 'EOF' > ~/.gitignore_global
__pycache__/
*.pyc
*.csproj
*.sln
*.slnx
.DS_Store
._.DS_Store
.vs/
.idea/
Thumbs.db
EOF
```

##### GIT LFS
```bash
# 1. Download the official pre-compiled ARM64 .zip payload
curl -L -o ~/Downloads/git-lfs-darwin-arm64.zip https://github.com/git-lfs/git-lfs/releases/download/v3.5.1/git-lfs-darwin-arm64-v3.5.1.zip

# 2. Extract the archive into a temporary directory
unzip ~/Downloads/git-lfs-darwin-arm64.zip -d ~/Downloads/git-lfs-mac

# 3. Inject the binary into the global macOS Unix path
sudo mv ~/Downloads/git-lfs-mac/git-lfs-3.5.1/git-lfs /usr/local/bin/

# 4. Grant executable permissions
sudo chmod +x /usr/local/bin/git-lfs

# 5. Eradicate temporary payloads
rm -rf ~/Downloads/git-lfs-darwin-arm64.zip ~/Downloads/git-lfs-mac

# 6. Initialize global hooks
git lfs install
```
```bash
# Applying to Repositories
git lfs update --force
```

---

# GIT CONFIGURATION
### Global Configuration
```bash
git config --global user.name "User NAME"
git config --global user.email "...@gmail.com"
````

### Local Configuration
```bash
git config --local user.name "User NAME"
git config --local user.email "...@gmail.com"
```

### View Configuration
```bash
git config --global --list
git config --local --list
```

### Create Personal Token on GITLAB
```bash
Command Plate > GitLab: Add Account to VS Code
```

---

# SSH KEY MANAGEMENT
### RSA
```bash
ssh-keygen -t rsa -b 4096 -C "...@gmail.com"
cat ~/.ssh/id_rsa.pub
```

### ED25519
```bash
ssh-keygen -t ed25519 -C "...@gmail.com"
cat ~/.ssh/id_ed25519.pub
```

### GitHub
```bash
# github.com/settings/keys --> New SSH key

ssh -T git@github.com   # type "yes"
```

### GitLab
```bash
# gitlab.com/settings/keys --> New SSH key

ssh -T git@gitlab.com
```

---

# REPOSITORY OPERATIONS
### Initialize a new Git repository
```bash
git init test_project
```

### Staging changes
```bash
git add .  |  git add -A
```

### Commit the staged changes
```bash
git commit -m "adding hello.txt"  
git commit --allow-empty-message -m $''  
git commit --amend --no-edit
```

### Adding a Remote
```bash
git remote add origin git@git...
```

### Pushing Changes
```bash
git push origin branch_name  
git push --force origin branch_name
```

### Pulling Changes
```bash
git pull  
git pull origin main
```

### Git Ignore
```bash
git add .gitignore
git commit -m "Update .gitignore to ignore helpers/"
git rm -r --cached .
git add .
git commit -m "Apply .gitignore rules: untrack ignored files"
```

---

# BRANCH OPERATIONS
### Set Main Branch
```bash
git config --global init.defaultBranch main
cd .../test_project
git branch -m main
```

### Create a New Branch
```bash
git branch v1_branch
```

### Create and Switch to a New Branch
```bash
git checkout -b v2_branch
```

### Switch Branch
```bash
git checkout v1_branch
```

### Merge Branch
```bash
git checkout main
git pull origin main
git merge v1_branch
git push origin main
```

### Delete Branch
##### Delete Locally
```bash
git branch -d v1_branch
```

##### Delete Remotely
```bash
git push origin --delete v1_branch
git pull --prune
```

### Checking Branches
```bash
git status
git branch --all
git log --all --oneline
```

---

# RESTORING CHANGES
### See a Reference of All Actions (for recovery)
```bash
git reflog
```

### Restore to Commit
```bash
git checkout commit_hash
```

### Restore All Files Before Commit
```bash
git restore .
```

### Revert all changes in the working directory
```bash
git checkout .
```

### Reset to a Previous Commit (merge state)
```bash
git reset --merge commit_hash
```

### Forcing a Hard Reset
```bash
git checkout main
git reset --hard commit_hash
git push --force origin main
```

### More Restoration Commands
```bash
git stash           # stash changes
git stash push      # hide current changes
git stash apply     # reapply the most recent stash 
git stash list      # view stashed entries
git stash pop       # reapply and remove the stash
git stash clear     # clear all stashed entries
```

---

# GITIGNORE
```bash
# Generic
*.env
*.csv
*.txt

# Ignore Virtual Environment
myEnv/

# Ignore Python bytecode and cache
.py_checkpoints/
.py_cache/
__pycache__/
```

---

# UNITY
### Unity Hub
```bash
Projects > New Project > Universal 3D
Project Name   : unity-3d-vr-project
Location       : %USERPROFILE%\GitHub
Uncheck        : Use AI Assistant
Uncheck        : Use Unity CLI
Source control : None

!Once the Unity Editor loads the default scene, close Unity completely to release file locks!
```

### Powershell
```bash
cd "%USERPROFILE%\GitHub\unity-3d-vr-project"
git init
git lfs install
```
```bash
nano .gitignore      # Linux | macOS

notepad .gitignore   # Windows
```
```bash
# Unity Cache and Build Output
[Ll]ibrary/
[Tt]emp/
[Oo]bj/
[Bb]uild/
[Bb]uilds/
[Ll]ogs/
[Uu]ser[Ss]ettings/
[Mm]emoryCaptures/

# Visual Studio / Rider / IDE Configurations
*.csproj
*.sln
*.slnx
*.suo
*.user
*.userprefs
*.pidb
*.booproj
.idea/
.vs/

# OS Generated Files
.DS_Store
Thumbs.db
```
```bash
git lfs track "*.skp"
git lfs track "*.skb"
git lfs track "*.fbx"
git lfs track "*.obj"
git lfs track "*.mat"
git lfs track "*.png"
git lfs track "*.jpg"
git lfs track "*.jpeg"
git lfs track "*.tif"
git lfs track "*.tiff"
git lfs track "*.psd"
git lfs track "*.tga"
git lfs track "*.mp3"
git lfs track "*.wav"
git lfs track "*.mp4"
```
```bash
git add .
git commit -m "Initial flat URP architecture with LFS and gitignore"
```

### GitHub
```bash
New Repository > unity-3d-vr-project
Visibility : Private
Uncheck    : README | license | .gitignore
```
```bash
git remote add origin https://github.com/KeremDUZENLI/unity-3d-vr-project.git
git branch -M main
git push -u origin main
```

### Cross-Platform Run
```bash
git lfs install
```
```bash
git clone https://github.com/KeremDUZENLI/unity-3d-vr-project.git
```
```bash
Unity Hub > Add > Add project from disk
```