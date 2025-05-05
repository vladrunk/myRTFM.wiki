### 📄 `install.sh`

<details>
<summary>Код скрипта под катом</summary>  

```bash
#!/bin/bash

set -e

echo "🔧 Updating system and installing base packages..."
sudo apt update && sudo apt install -y \
  zsh git curl wget unzip htop fzf bat eza \
  zsh-autosuggestions zsh-syntax-highlighting

# ──────────────────────────────────────────────
# 🌀 Install Oh My Zsh
# ──────────────────────────────────────────────
echo "🌀 Installing Oh My Zsh..."
if [ ! -d "$HOME/.oh-my-zsh" ]; then
  export RUNZSH=no
  sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
else
  echo "⚠️ Oh My Zsh already exists at $HOME/.oh-my-zsh — skipping installation"
fi

# ──────────────────────────────────────────────
# 🎨 Install Powerlevel10k
# ──────────────────────────────────────────────
echo "🎨 Installing Powerlevel10k theme..."
if [ ! -d "$HOME/.oh-my-zsh/custom/themes/powerlevel10k" ]; then
  git clone --depth=1 https://github.com/romkatv/powerlevel10k.git \
    "$HOME/.oh-my-zsh/custom/themes/powerlevel10k"
else
  echo "⚠️ Powerlevel10k already exists — skipping clone"
fi

# ──────────────────────────────────────────────
# 🧾 Write .zshrc
# ──────────────────────────────────────────────
echo "🧾 Writing new ~/.zshrc configuration..."
cat > ~/.zshrc <<'EOF'
# Enable Powerlevel10k instant prompt
if [[ -r "${XDG_CACHE_HOME:-$HOME/.cache}/p10k-instant-prompt-${(%):-%n}.zsh" ]]; then
  source "${XDG_CACHE_HOME:-$HOME/.cache}/p10k-instant-prompt-${(%):-%n}.zsh"
fi

export ZSH="$HOME/.oh-my-zsh"
ZSH_THEME="powerlevel10k/powerlevel10k"

zstyle ':omz:update' mode reminder
COMPLETION_WAITING_DOTS="true"
DISABLE_UNTRACKED_FILES_DIRTY="true"

plugins=(
  git
  z
  command-not-found
)

source $ZSH/oh-my-zsh.sh

export PATH="$HOME/.local/bin:$PATH"

autoload -Uz compinit
compinit -C

compdef _files copyfile
compdef _files cf
compdef _files pastefile
compdef _files pf

# Aliases
alias cls="clear"
alias reload="source ~/.zshrc"
alias ls='eza -lah'
alias ll='eza -l'
alias la='eza -la'
alias cat='batcat'
alias top='htop'
alias cf='copyfile'
alias pf='pastefile'

# Functions
copyfile() {
  if [[ -f "$1" ]]; then
    cat "$1" | tee >(xclip -selection clipboard >/dev/null 2>&1) >/dev/null || echo "📋 '$1' ready to paste manually"
  else
    echo "❌ File '$1' not found"
  fi
}

pastefile() {
  if [[ -n "$1" ]]; then
    echo "Paste the clipboard content below (Ctrl+D to save):"
    cat > "$1" && echo "📥 Saved into '$1'"
  else
    echo "❌ Provide a filename"
  fi
}

# Zsh enhancements
source /usr/share/zsh-autosuggestions/zsh-autosuggestions.zsh
source /usr/share/zsh-syntax-highlighting/zsh-syntax-highlighting.zsh

[[ ! -f ~/.p10k.zsh ]] || source ~/.p10k.zsh
EOF

# ──────────────────────────────────────────────
# 🐚 Set Zsh as default shell (safely)
# ──────────────────────────────────────────────
ZSH_PATH=$(which zsh)
echo "🔍 Checking if $ZSH_PATH is in /etc/shells..."
if ! grep -qx "$ZSH_PATH" /etc/shells; then
  echo "➕ Adding $ZSH_PATH to /etc/shells..."
  echo "$ZSH_PATH" | sudo tee -a /etc/shells
fi

echo "🔁 Changing default shell to Zsh..."
chsh -s "$ZSH_PATH"

echo "✅ Setup complete. Launching Zsh..."
exec "$ZSH_PATH"
```
    
</details>   
   
---

### ✅ Как использовать:

1. Скопируй файл:

   ```bash
   nano install.sh
   ```

2. Вставь содержимое, сохрани, сделай исполняемым:

   ```bash
   chmod +x install.sh
   ```

3. Запусти:

   ```bash
   ./install.sh
   ```