# Workflow

The theme builder generates a new theme based on:
1. a set of default configs that contain base settings
2. a theme-specific configuration that defines additions / differences to the
   theme

## Directory Structure


# Configuration Options

## File Operations

**Appending contents of a theme-specific file**

All themes support overwriting or appending arbitrary files for each tool /
program. Simple pass a list to the tool's settings indicating the source file
and the destination file:

```yaml

tool_name:
    append:
        - from: filename
          to: filename
```

The root for the `from` path is `<theme-name>/<tool-name>`. The `to` path should
be formatted as `<tool-name>/<file>`. This is because the file that gets
modified is in the `build` directory for the theme, meaning that the append
happens BEFORE the config file lands in it's final destination. 

As an example, consider a theme with this tree structure:

```
themes/i3_catppuccin/
├── colors
│   └── colorscheme.json
├── fish
│   └── config.fish
├── i3
│   └── config
├── pallet.png
└───theme.yaml
```

And this `theme.yaml`

```yaml
wallpaper: 
  method: feh
  file: darker_unicat.png

colors:
  method: manual

font_family: JetBrainsMono Nerd Font Mono

i3: 
  append: 
    - from: config
      to: i3/config

fish: 
  feats: 
    - fastfetch
  append:
    - from: config.fish
      to: fish/config.fish

```

This will instruct the theme builder to append the contents of
`themes/i3_catppuccin/fish/fish.config` to
`theme/i3_catppuccin/build/fish/fish.config`


## Non-program-specific configurations
WIP

### Colorscheme
WIP
### Wallpapers
WIP
## Program configurations
WIP
### Alacritty
WIP
### Bash
WIP
### Fish
WIP
### Hyprland
WIP
### i3 
WIP
### Kitty
WIP
### Neovim
WIP
### Picom
WIP
### Polybar
WIP
### Rofi
WIP
### Tmux 
WIP
### Waybar
