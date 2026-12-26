# Dot files for my linux i3 configuation.
## Prerequisites:
1. alacritty
2. dunst
3. i3
4. neovim
5. picom
6. polybar
7. rofi
8. stow
## Installation:
1. Clone the repo in your home directory:
```git clone https://github.com/ScepticMaku/.dots.git```
2. Go to the .dots directory by using cd:
```cd .dots```
3. Then use the stow command to create a symlink for the folders to the .config:
```stow -t ~/.config *```
## Uninstall:
```
cd dots
stow -D *
```
