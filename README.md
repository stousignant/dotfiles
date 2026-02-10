# dotfiles

My personal Linux configuration files (Ubuntu/Debian).

## What's Included

- `.bashrc` — shell aliases, prompt, environment variables
- `.tmux.conf` — tmux configuration and key bindings

## Quick Setup (New Machine)

### Option 1: Clone & Symlink (Recommended for home)

```bash
# Clone the repo
git clone https://github.com/stousignant/dotfiles.git ~/dotfiles

# Create symlinks (changes to dotfiles/ will auto-apply)
ln -sf ~/dotfiles/.bashrc ~/.bashrc
ln -sf ~/dotfiles/.tmux.conf ~/.tmux.conf

# Reload
source ~/.bashrc
tmux source-file ~/.tmux.conf  # if tmux is running
```

### Option 2: Clone & Copy (Recommended for work laptop)

```bash
# Clone the repo
git clone https://github.com/stousignant/dotfiles.git ~/dotfiles

# Copy files
cp ~/dotfiles/.bashrc ~/.bashrc
cp ~/dotfiles/.tmux.conf ~/.tmux.conf

# Reload
source ~/.bashrc
```

## Updating

### If you used symlinks (Option 1):
```bash
cd ~/dotfiles
git pull
# Changes apply immediately
```

### If you copied files (Option 2):
```bash
cd ~/dotfiles
git pull
cp .bashrc .tmux.conf ~/
source ~/.bashrc
```

## Work/Personal Sync

For machine-specific configs, create local override files:
- `~/.bashrc.local` — sourced by `.bashrc` if it exists (add this to your .bashrc: `[ -f ~/.bashrc.local ] && source ~/.bashrc.local`)
- `~/.tmux.local.conf` — included by `.tmux.conf` if it exists (add to .tmux.conf: `source-file ~/.tmux.local.conf`)

## Notes

- Designed for Ubuntu/Debian-based systems
- Paths and tools assume a standard Linux environment
- Adjust as needed for your setup
