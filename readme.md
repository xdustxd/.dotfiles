Установка zsh вместе с конфигрурацией для linux
```bash
sudo apt update && sudo apt upgrade -y
sudo apt install curl zsh starship zsh-autosuggestions zsh-syntax-highlighting -y
curl -o ~/.zshrc https://raw.githubusercontent.com/xdustxd/.dotfiles/refs/heads/main/zsh-linux/.zshrc
chsh -s $(which zsh)
zsh
```

Установка starship конфигрурации 
```bash
mkdir -p ~/.config & curl -o ~/.config/starship.toml https://raw.githubusercontent.com/xdustxd/.dotfiles/refs/heads/main/starship/.config/starship.toml
```

