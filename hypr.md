# Hyprland Configuration Customization

This document summarizes the changes made from Omarchy's default settings to help reproduce the same configuration in other environments.

## Configuration File Locations

- Main config: `~/.config/hypr/hyprland.conf`
- Custom configuration files:
  - `~/.config/hypr/bindings.conf` - Key bindings
  - `~/.config/hypr/envs.conf` - Environment variables
  - `~/.config/hypr/input.conf` - Input device settings
  - `~/.config/hypr/monitors.conf` - Monitor configuration
  - `~/.config/hypr/looknfeel.conf` - Appearance settings
  - `~/.config/hypr/autostart.conf` - Autostart processes
  - `~/.config/hypr/hypridle.conf` - Idle management
  - `~/.config/hypr/hyprlock.conf` - Lock screen
  - `~/.config/hypr/hyprsunset.conf` - Night light settings

## Major Changes

### 1. Monitor Configuration (`monitors.conf`)

**Clamshell Mode**
```conf
# Disable eDP-1 when lid closes
bindl = , switch:on:Lid Switch, exec, hyprctl keyword monitor "eDP-1, disable"

# Enable eDP-1 when lid opens
bindl = , switch:off:Lid Switch, exec, hyprctl keyword monitor "eDP-1,1600x2560,auto,2,transform,3"

# Manual toggle (Super + Shift + I)
bind = SUPER SHIFT, I, exec, hyprctl keyword monitor "$(hyprctl monitors -j | jq -r 'map(select(.name == "eDP-1")) | if length > 0 and .[0].disabled == false then "eDP-1, disable" else "eDP-1,1600x2560,auto,2,transform,3" end')"
```

### 2. Key Bindings (`bindings.conf`)

**Application Launches**
```conf
$terminal = uwsm-app -- alacritty
$browser = omarchy-launch-browser

bindd = SUPER, RETURN, Terminal, exec, $terminal --working-directory="$(omarchy-cmd-terminal-cwd)"
bindd = SUPER SHIFT, F, File manager, exec, uwsm-app -- nautilus --new-window
bindd = SUPER SHIFT, B, Browser, exec, $browser
bindd = SUPER SHIFT ALT, B, Browser (private), exec, $browser --private
bindd = SUPER SHIFT, M, Music, exec, omarchy-launch-or-focus spotify
bindd = SUPER SHIFT, N, Editor, exec, omarchy-launch-editor
bindd = SUPER SHIFT, T, Activity, exec, $terminal -e btop
bindd = SUPER SHIFT, D, Docker, exec, $terminal -e lazydocker
bindd = SUPER SHIFT, G, Signal, exec, omarchy-launch-or-focus signal "uwsm-app -- signal-desktop"
bindd = SUPER SHIFT, O, Obsidian, exec, omarchy-launch-or-focus "^obsidian$" "uwsm-app -- obsidian -disable-gpu --enable-wayland-ime"
bindd = SUPER SHIFT, W, Typora, exec, uwsm-app -- typora --enable-wayland-ime
bindd = SUPER SHIFT, SLASH, Passwords, exec, uwsm-app -- 1password
```

**Web App Launches**
```conf
bindd = SUPER SHIFT, A, ChatGPT, exec, omarchy-launch-webapp "https://chatgpt.com"
bindd = SUPER SHIFT ALT, A, Grok, exec, omarchy-launch-webapp "https://grok.com"
bindd = SUPER SHIFT, C, Calendar, exec, omarchy-launch-webapp "https://app.hey.com/calendar/weeks/"
bindd = SUPER SHIFT, E, Email, exec, omarchy-launch-webapp "https://app.hey.com"
bindd = SUPER SHIFT, Y, YouTube, exec, omarchy-launch-webapp "https://youtube.com/"
bindd = SUPER SHIFT ALT, G, WhatsApp, exec, omarchy-launch-or-focus-webapp WhatsApp "https://web.whatsapp.com/"
bindd = SUPER SHIFT CTRL, G, Google Messages, exec, omarchy-launch-or-focus-webapp "Google Messages" "https://messages.google.com/web/conversations"
bindd = SUPER SHIFT, X, X, exec, omarchy-launch-webapp "https://x.com/"
bindd = SUPER SHIFT ALT, X, X Post, exec, omarchy-launch-webapp "https://x.com/compose/post"
```

**Launcher Configuration**
```conf
bindd = SUPER, SPACE, Launch apps, exec, ~/.local/share/omarchy/bin/omarchy-launch-walker
```

**Group Navigation (TAB key reassignment)**
```conf
unbind = SUPER, TAB
unbind = SUPER SHIFT, TAB

bind = SUPER, TAB, changegroupactive, f
bind = SUPER SHIFT, TAB, changegroupactive, b
```

**Screenshot (PRINT key reassignment)**
```conf
unbind = SUPER, P
unbind = SUPER SHIFT, P

bindd = SUPER, P, Screenshot to clipboard, exec, omarchy-cmd-screenshot smart clipboard
bindd = SUPER SHIFT, P, Screenrecording, exec, omarchy-menu screenrecord
```

### 3. Environment Variables (`envs.conf`)

```conf
env = TERMINAL,alacritty
```

### 4. Idle Configuration (`hypridle.conf`)

```conf
general {
    lock_cmd = omarchy-lock-screen
    before_sleep_cmd = loginctl lock-session
    after_sleep_cmd = hyprctl dispatch dpms on
    inhibit_sleep = 3
}

listener {
    timeout = 3600  # 1 hour - screensaver
    on-timeout = pidof hyprlock || omarchy-launch-screensaver
}

listener {
    timeout = 3630  # 1 hour 30 sec - lock
    on-timeout = loginctl lock-session
}

listener {
    timeout = 3660  # 1 hour 1 min - screen off
    on-timeout = hyprctl dispatch dpms off
    on-resume = hyprctl dispatch dpms on && brightnessctl -r
}
```
