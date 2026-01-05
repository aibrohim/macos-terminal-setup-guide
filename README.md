# My Terminal Setup Guide 🚀

After customizing my terminal, here's my setup that makes the command line actually enjoyable to use!

## Core Setup

### Terminal: [iTerm2](https://iterm2.com/)
```bash
brew install --cask iterm2
```

### Shell: Oh My Zsh
```bash
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
```

### Zsh Plugins
Install these awesome plugins for better terminal experience:

**zsh-autosuggestions** - suggests commands as you type
```bash
git clone https://github.com/zsh-users/zsh-autosuggestions ~/.oh-my-zsh/custom/plugins/zsh-autosuggestions
```

**zsh-syntax-highlighting** - colors commands green if valid, red if not
```bash
git clone https://github.com/zsh-users/zsh-syntax-highlighting ~/.oh-my-zsh/custom/plugins/zsh-syntax-highlighting
```

Edit `~/.zshrc` and update the plugins line:
```bash
plugins=(git zsh-autosuggestions zsh-syntax-highlighting)
```

### Prompt: [Starship](https://starship.rs/)
```bash
brew install starship
echo 'eval "$(starship init zsh)"' >> ~/.zshrc
```

### Theme: Dracula
```bash
curl -o ~/Downloads/Dracula.itermcolors https://raw.githubusercontent.com/dracula/iterm/master/Dracula.itermcolors
```
Then: `iTerm2 > Settings > Profiles > Colors > Color Presets > Import`

### Font: FiraCode Nerd Font
```bash
brew tap homebrew/cask-fonts
brew install --cask font-fira-code-nerd-font
```
Then: `iTerm2 > Settings > Profiles > Text > Font > FiraCode Nerd Font`

## Better CLI Tools

### eza - colorful file listing
```bash
brew install eza
echo "alias ls='eza --icons'" >> ~/.zshrc
echo "alias ll='eza -l --icons'" >> ~/.zshrc
echo "alias la='eza -la --icons'" >> ~/.zshrc
```

### bat - syntax highlighting for `cat`
```bash
brew install bat
echo "alias cat='bat'" >> ~/.zshrc
```

### fzf - fuzzy search through command history
```bash
brew install fzf
$(brew --prefix)/opt/fzf/install
```
Use `Ctrl + R` to search through your command history!

### tldr - simpler man pages
```bash
brew install tldr
```

## iTerm2 Settings

### Natural Text Editing
- Go to: `Settings > Profiles > Keys > Key Mappings > Presets`
- Select: **Natural Text Editing**
- This enables `Option + Arrow` to jump words, `Cmd + Arrow` for line start/end

### Better Cursor
- Go to: `iTerm2 > Settings > Profiles > Text`
- Set cursor to: **Vertical bar**
- Enable: **Blinking cursor**

## Useful Keyboard Shortcuts

### Navigation
- `Ctrl + a` - jump to start of line
- `Ctrl + e` - jump to end of line
- `Option + ←/→` - jump by word
- `Ctrl + r` - search command history (with fzf)

### Editing
- `Ctrl + k` - cut from cursor to end of line
- `Ctrl + u` - cut from cursor to start of line
- `Ctrl + w` - delete word before cursor
- `Ctrl + y` - paste what you cut
- `Ctrl + l` - clear screen

### iTerm2 Splits
- `Cmd + D` - split vertically
- `Cmd + Shift + D` - split horizontally
- `Cmd + [` or `]` - switch between panes

## Apply Changes
```bash
source ~/.zshrc
```

## Backup Your Config

### Backup dotfiles
```bash
cp ~/.zshrc ~/Documents/zshrc-backup
cp ~/.config/starship.toml ~/Documents/starship-backup 2>/dev/null
```

### Export iTerm2 profile
- Go to: `Settings > Profiles`
- Select your profile
- Click: `Other Actions` (bottom left) → `Save Profile as JSON`
- Keep this file for future setups!

## Screenshots

![ls command](screenshots/screenshot-ls.png)

![cat command](screenshots/screenshot-cat.png)

![btop command](screenshots/screenshot-btop.png)

---

**Enjoy your new terminal setup!** 🎉

Feel free to customize further and make it your own!