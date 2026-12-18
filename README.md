# Gruber Darker for swaylock

A [Gruber Darker](https://github.com/blazkowolf/gruber-darker.nvim) lock screen for [swaylock-effects](https://github.com/jirutka/swaylock-effects): a blurred screenshot, a clock and a thin ring.

- The ring is `#453d41` and turns yellow (`#ffdd33`) while it checks the password.
- A wrong password turns the ring red (`#f43841`).
- The inside of the ring is a translucent `#181818`.

The `screenshots`, `effect-*` and `clock` options need swaylock-effects. Plain swaylock rejects them.

## Install

swaylock has no include, so this file is the whole config:

```sh
mkdir -p ~/.config/swaylock
curl -fsSL https://raw.githubusercontent.com/jaborvs/gruber-darker-swaylock/main/config \
  -o ~/.config/swaylock/config
```

Run `swaylock` to try it. The config sets `daemonize`, so swaylock forks once the screen is locked and swayidle does not wait on it.

## Related

- [gruber-darker-foot](https://github.com/jaborvs/gruber-darker-foot): the terminal.
- [gruber-darker-sway](https://github.com/jaborvs/gruber-darker-sway): window borders and the swaybar.
- [gruber-darker-waybar](https://github.com/jaborvs/gruber-darker-waybar): Waybar.
- [gruber-darker-mako](https://github.com/jaborvs/gruber-darker-mako): notifications.
- [gruber-darker-rofi](https://github.com/jaborvs/gruber-darker-rofi): the launcher.
- [gruber-darker-omp](https://github.com/jaborvs/gruber-darker-omp): the omp coding agent.
- [gruber-minimal-obsidian](https://github.com/jaborvs/gruber-minimal-obsidian): a minimal Obsidian theme.
- [gruber-darker-minimal](https://github.com/jaborvs/gruber-darker-minimal): the zsh prompt.

## Credits

The palette comes from [blazkowolf/gruber-darker.nvim](https://github.com/blazkowolf/gruber-darker.nvim), based on the Emacs theme by Jason Blevins and its update by rexim. MIT licence.
