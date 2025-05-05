## 🧰 Установка и настройка Zsh-окружения (Oh My Zsh + Powerlevel10k)

Следующая инструкция предназначена для быстрой настройки shell-окружения разработчика на **macOS / Linux / WSL**.  
Включает: `zsh`, `oh-my-zsh`, `powerlevel10k`, полезные алиасы, автодополнение, расширенные утилиты (`bat`, `eza`, `htop`), пользовательские функции.

---

### 👤 Настройка юзера для установки brew

#### Установка sudo пароля для ubuntu:
```bash
sudo passwd ubuntu
```

---

### 📦 Установка зависимостей

#### 1. Установить Homebrew (если не установлен):
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

#### 2. Установить инструменты:
```bash
brew install zsh git bat eza htop fzf \
  zsh-autosuggestions zsh-syntax-highlighting powerlevel10k
```

---

### ⚙️ Установка Oh My Zsh

```bash
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
```

---

### 🎨 Исправление проблемы с Powerlevel10k

По умолчанию Oh My Zsh не видит тему, установленную через Homebrew.  
Выполни команду для её подключения:

```bash
mkdir -p ~/.oh-my-zsh/custom/themes
ln -s /opt/homebrew/share/powerlevel10k/powerlevel10k.zsh-theme ~/.oh-my-zsh/custom/themes/powerlevel10k.zsh-theme
```

Теперь в `.zshrc` можно использовать:
```zsh
ZSH_THEME="powerlevel10k"
```

---

### 🧾 Конфигурация `.zshrc`

Замените содержимое файла `~/.zshrc` на следующее:

<details>
<summary>Нажмите, чтобы развернуть конфигурацию</summary>

````zsh
# Enable Powerlevel10k instant prompt. Should stay close to the top of ~/.zshrc.
if [[ -r "${XDG_CACHE_HOME:-$HOME/.cache}/p10k-instant-prompt-${(%):-%n}.zsh" ]]; then
  source "${XDG_CACHE_HOME:-$HOME/.cache}/p10k-instant-prompt-${(%):-%n}.zsh"
fi

# ──────────────────────────────────────────────
# 🛠️ Oh My Zsh
# ──────────────────────────────────────────────
export ZSH="$HOME/.oh-my-zsh"
ZSH_THEME="powerlevel10k"

zstyle ':omz:update' mode reminder
COMPLETION_WAITING_DOTS="true"
DISABLE_UNTRACKED_FILES_DIRTY="true"

plugins=(
  git
  docker
  z
  npm
  command-not-found
)

source $ZSH/oh-my-zsh.sh

# ──────────────────────────────────────────────
# 🌐 Локализация и язык
# ──────────────────────────────────────────────
export LANG=en_US.UTF-8
export LC_CTYPE=en_US.UTF-8
export LC_ALL=en_US.UTF-8

# ──────────────────────────────────────────────
# 📁 Пути и окружение
# ──────────────────────────────────────────────
export PNPM_HOME="$HOME/Library/pnpm"
export PATH="/opt/homebrew/bin:$PNPM_HOME:$PATH"

export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && . "$NVM_DIR/nvm.sh"
[ -s "$NVM_DIR/bash_completion" ] && . "$NVM_DIR/bash_completion"

# ──────────────────────────────────────────────
# 🐳 Docker CLI автодополнение
# ──────────────────────────────────────────────
fpath=(/Users/vld/.docker/completions $fpath)
autoload -Uz compinit
compinit -C

# 🧠 Автодополнение путей для пользовательских функций
compdef _files copyfile
compdef _files cf
compdef _files pastefile
compdef _files pf

# ──────────────────────────────────────────────
# 🌐 Ngrok автодополнение
# ──────────────────────────────────────────────
if command -v ngrok &>/dev/null; then
  eval "$(ngrok completion)"
fi

# ──────────────────────────────────────────────
# 🌈 Zsh Enhancements
# ──────────────────────────────────────────────
source /opt/homebrew/share/zsh-autosuggestions/zsh-autosuggestions.zsh
source /opt/homebrew/share/zsh-syntax-highlighting/zsh-syntax-highlighting.zsh

# ──────────────────────────────────────────────
# ⚡ Полезные алиасы
# ──────────────────────────────────────────────
alias cls="clear"
alias zshconfig="code ~/.zshrc"
alias reload="source ~/.zshrc"
alias ls='eza -lah --icons'
alias ll='eza -l'
alias la='eza -la'
alias cat='bat'
alias top='htop'
alias cf='copyfile'
alias pf='pastefile'

# ──────────────────────────────────────────────
# 🔋 Проверка состояния аккумулятора
# ──────────────────────────────────────────────
battery_health() {
  echo "🔋 Battery Status:"
  system_profiler SPPowerDataType | grep -E "Cycle Count|Full Charge Capacity|Condition"
}

# 📋 Копирование файла в буфер обмена
copyfile() {
  if [[ -f "$1" ]]; then
    pbcopy < "$1" && echo "📋 '$1' copied to clipboard"
  else
    echo "❌ File '$1' not found"
  fi
}

# 📥 Вставка содержимого буфера в файл
pastefile() {
  if [[ -n "$1" ]]; then
    pbpaste > "$1" && echo "📥 Clipboard pasted into '$1'"
  else
    echo "❌ Provide a filename to paste into"
  fi
}

# ──────────────────────────────────────────────
# ⚙️ Powerlevel10k конфигурация
# ──────────────────────────────────────────────
[[ ! -f ~/.p10k.zsh ]] || source ~/.p10k.zsh
````

</details>

---

### 🚀 Завершение

- ✅ Перезапустить терминал или выполнить:
  ```bash
  source ~/.zshrc
  ```

- ✅ При первом запуске `powerlevel10k` предложит настроить интерфейс.