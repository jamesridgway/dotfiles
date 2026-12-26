# dotfiles

Personal configuration for [Omarchy](https://omarchy.org/) 4.
[GNU Stow](https://www.gnu.org/software/stow/) controls the files.

The [Omarchy Manual's Dotfiles chapter](https://omarchy.org/manual/dotfiles/)
tells you to use Stow. The manual says that `~/.config` is yours:

> Omarchy is primarily configured through the so-called dotfiles that live in
> `~/.config`. Those are considered your files for your changes.
>
> If you end up making a lot of changes to tweak your own setup, it's a good
> idea to backup all these dotfiles. Stow is a great way to do that.

## Layout

Each top-level directory is a stow *package*. In a package, the path is the
same as the path below `$HOME`:

```
omarchy/.config/omarchy/branding/about.txt   ->   ~/.config/omarchy/branding/about.txt
```

| Package     | Contents                                                                                                 |
|-------------|----------------------------------------------------------------------------------------------------------|
| `omarchy`   | About text, screensaver text, `shell.json` (bar layout, idle times), wallpaper, hooks                    |
| `hypr`      | `bindings.lua`, `monitors.lua`, the per-host files in `hypr/hosts/`                                      |
| `kitty`     | Terminal configuration                                                                                   |
| `btop`      | Resource monitor                                                                                         |
| `tmux`      | tmux configuration                                                                                       |
| `git`       | git aliases and defaults                                                                                 |
| `autostart` | 1Password autostart entry                                                                                |
| `ssh`       | 1Password SSH agent (`IdentityAgent`), `Include` of the private hosts in `~/.ssh/config.d/`              |

## Install on a new machine

```bash
sudo pacman -S --needed stow
git clone git@github.com:jamesridgway/dotfiles.git ~/projects/dotfiles
cd ~/projects/dotfiles
./bootstrap
```

The `bootstrap` script does these steps:

1. Find each package.
2. Set the mode of `ssh/.ssh/config` to 600.
3. Do a test run, and show the plan.
4. Ask you for approval.
5. Make the symbolic links.
6. Clone and stow the private companion repo (see below).
7. Install the packages that the configuration assumes.
8. Install the third-party plugins in `plugins.txt`.
9. Run the scripts in `setup/` that changed since the last run.

The test run looks for a file that is already at a target path. The script
compares each such file with the copy in this repo. When every one of these
files is equal to its copy, byte for byte, the script offers to replace them
with symbolic links. It moves each file aside before it makes the links, and
it puts each file back if the run stops for any reason before the links exist.

When any of these files differs from its copy, the script stops and changes
nothing. It lists every file with a mark: `≠` for a file that differs, and `=`
for a file that is equal and that the script will handle on the next run. For
each `≠` file, delete the file to keep the repo's version, or run
`stow --adopt` (see below) to keep the file's content.

If all the symbolic links are already correct, the script tells you that there
is no work to do.

The script exits with status 0 when it finds no problem. It exits with status 1
when it finds a conflict, or when a package or a plugin does not install. A
package or a plugin that does not install stops neither the other packages and
plugins nor the rest of the run.

## Private hosts

This repo is public, so SSH hosts do not go in `ssh/.ssh/config`. That file
starts with `Include config.d/*`, and the hosts live in the private repo
`jamesridgway/dotfiles-private`, under `ssh/.ssh/config.d/`. The private repo
has the same layout as this one: each top-level directory is a stow package.

`./bootstrap` clones it to `../dotfiles-private` (or to `$DOTFILES_PRIVATE`)
and stows it. If the clone fails, the step warns and the run continues: the
public configuration works without it. `.gitignore` here ignores everything in
`ssh/.ssh/` except `config`, so a host file cannot land in this repo by
accident.

Git works the same way. `git/.config/git/config` includes
`~/.config/git/config.private`, which the private repo provides, for settings
that name a private host, such as a credential helper for a work GitLab. The
include comes before `config.local`, so a per-machine value still wins.

To add a host, edit `~/.ssh/config.d/hosts` or `~/.config/git/config.private`
(both link into the private repo), then commit and push in
`../dotfiles-private`.

## Packages

Step 7 installs the tools that the configuration in this repo assumes, but that
no package depends on. There are three:

| Package            | Command   | Why it is here                              |
|--------------------|-----------|---------------------------------------------|
| `hyprmon-bin`      | `hyprmon` | Arranges monitors in a TUI                  |
| `todoist-appimage` | `todoist` | `Super + Shift + T` opens its desktop entry |
| `networkmanager`   | `nmcli`   | The VPN work uses `nmcli`                   |

The step tests for the command, not for the package, because the command is
what the configuration actually needs.

It installs a missing one with `yay`, or with `paru` if there is no `yay`. An
AUR helper installs from the repos as well, so one helper covers all three.
Without a helper, a package that is in the repos still comes from
`sudo pacman -S --needed`, which is the case for `networkmanager`. Only an AUR
package -- `hyprmon-bin` and `todoist-appimage` -- really needs a helper, and a
package that cannot be installed is reported and does not stop the run. The
install does not pass `--noconfirm`, because an AUR build asks you to read a
`PKGBUILD` and `sudo` asks for a password.

Note that HyprMon writes monitor rules to `~/.config/hypr/hyprmon.lua` and adds
`require("hyprmon")` to the end of `hyprland.lua`. Hyprland gives the last rule
that matches a monitor, so those rules beat the rules in `hypr/monitors.lua`,
and this repo does not track them. Use HyprMon to work out an arrangement. Then
copy the result into `hypr/monitors.lua` and delete the `require` line.

The script writes colour when the output goes to a terminal. It writes plain
text to a file or to a pipe, and it obeys the `NO_COLOR` variable.

To install the packages without the script:

```bash
stow --no-folding -t "$HOME" omarchy hypr kitty btop tmux git autostart ssh
chmod 600 ssh/.ssh/config
```

Always use `--no-folding`. Without this option, Stow can replace a full
directory with one symbolic link. With this option, the directories stay, and
Stow makes a symbolic link for each file. This is necessary in
`~/.config/omarchy/`, because Omarchy writes its own files into the same
directories. Those files must not go into this repo.

To remove a package: `stow -D -t "$HOME" <package>`.

## How Omarchy writes to the linked files

Omarchy uses two different methods to write to these files. The results of the
two methods are not the same.

**Method 1: `cp -f`.** `omarchy-refresh-config` uses `cp -f`. This command
writes through a symbolic link, and the link stays. The new content from
Omarchy goes into this repo, where you see it as a usual `git diff`. Examine
the change. Then keep it, or remove it. This is the most important reason for
this setup.

**Method 2: `sed -i`.** `omarchy-hyprland-monitor-scaling` uses `sed -i`. This
command does not write through a symbolic link. It writes a temporary file and
moves that file over the target. The result is a regular file in the position
of the symbolic link. The repo then has no connection to `~/.config/`, and you
get no error message.

Do not try to stop method 2 with a multi-line table. A table on more than one
line makes the `sed -i` search fail, but it also breaks Omarchy. Four Omarchy
tools read `monitors.lua` with regular expressions. They understand only the
layout of Omarchy's own file. If a parse fails, Omarchy restores an old scale
after a lock, an unlock, or a similar event. The display then changes to a
scale that you did not select, and no tool reports an error.

Therefore `hypr/monitors.lua` keeps Omarchy's layout:

- Keep the two `local omarchy_gdk_scale` and `local omarchy_monitor_scale`
  lines. Keep each one at the start of a line. Do not change the spacing.
- Keep each `hl.monitor()` call on one line.

Therefore method 2 stays possible. This is acceptable, because the result is
visible and easy to repair. `./bootstrap` reports a conflict for the file. This
command makes the symbolic link again and keeps the new content:

```bash
stow --adopt --no-folding -t "$HOME" hypr
git diff        # examine what Omarchy wrote, then keep it or remove it
```

## Per-host configuration

All machines use the same `hypr/monitors.lua`. The `output = ""` rule sets the
scale of the panel of the machine that you are on. Leave that panel to this
rule, because Omarchy writes the scale of the current panel to it.

Give the panel of a different machine its own rule. Such a rule uses `desc:` to
select a monitor. Therefore a rule for a panel that you did not connect has no
effect. The rules for all machines stay in one file. This also gives correct
results when you connect a laptop to a dock.

`desc:` makes a match on the start of the text `<make> <model> <serial>`. Use
the make and the model to select every panel of one type. Add the serial to
select one panel. The serial is the only way to tell two identical panels
apart.

To find the string for a rule:

```bash
hyprctl -j monitors all | jq -r '.[].description'
```

`jamesdesktop` has three identical DELL U2715H panels. Each one therefore has a
rule with a serial. Each rule also gives a position, in place of `auto`,
because `auto` puts the panels in the sequence that Hyprland finds them, and
that sequence is not the sequence on the desk.

`GDK_SCALE` is not in a per-host file. It is `omarchy_gdk_scale` in
`monitors.lua`, because `omarchy-hyprland-monitor-scaling` writes it together
with the monitor scale. A second copy in a per-host file becomes stale.

Put other per-machine settings in `hypr/hosts/<hostname>.lua`. Hyprland loads
this file if the file exists. If the file does not exist, Hyprland continues and
gives no error message.

Git has its own per-host mechanism. The last lines of `git/.config/git/config`
include `~/.config/git/config.local`. That file is not in this repo. Write the
settings of one machine into it, for example a work email:

```ini
[user]
	email = james@example.com
```

Git reads the include after the rest of the config, so a value in
`config.local` wins. Git gives no error when the file does not exist, so a
machine without the file uses the defaults from this repo. Note that
`git config --global user.email` does not show the result, because `--global`
reads one file without its includes. Use `git config user.email` to see the
value that git really uses.

These are four results from Hyprland 0.56.2. The first two come from
`CMonitorRuleManager::get()` and `CMonitor::matchesStaticSelector()` in the
source code:

- **A specific rule has priority over the `output = ""` fallback rule.** The
  sequence of the rules has no effect. Do not sort the rules. Hyprland compares
  an empty selector with the NAME of the output, and a name is never empty.
  Therefore the fallback rule matches nothing in the main loop. Hyprland uses
  it only in a second loop, after no specific rule made a match.
- **Between two specific rules, the last rule wins.** Hyprland reads the rules
  in reverse sequence and uses the first match. A `desc:` rule has no priority
  over a rule that gives the name of an output. Therefore a file that Hyprland
  loads after `monitors.lua` replaces these rules, and gives no message. This
  is what `hyprmon.lua` does. Read the note in the **Packages** section.
- **Hyprland changes an incorrect scale to the nearest correct scale, and gives
  no message.** A scale is correct only if it divides the pixel dimensions of
  the panel into whole numbers. On a 2560x1600 panel, a scale of 1.5 gives
  1706.67 pixels, and Hyprland changes the scale to 1.6. If Hyprland does not
  use the scale that you set, do the calculation first. Then examine the rule.
- **Do not use `os.getenv("HOSTNAME")` to select the per-host file.**
  `HOSTNAME` is a bash shell variable, and bash does not export it. Therefore
  the Lua code in Hyprland reads `nil`. `require_optional` gives no error for a
  module that it cannot find. Therefore the per-host file never loads, and
  nothing tells you about the failure. Read `/etc/hostname` in place of the
  variable.

### Workspaces

Omarchy 4.5 gives every monitor its own workspaces 1 to 10. `Super + 3` goes to
the third workspace of the monitor that has focus, and the bar shows the
workspaces of each monitor as 1 to 10. Internally Omarchy gives each physical
monitor (make, model and serial) a block of ten global workspace IDs, 1-10,
11-20, 21-30, and records the block for each monitor in
`~/.local/state/omarchy/monitor-workspaces`.

This repo used to pin workspaces to screens with `hl.workspace_rule` (5 6 7 on
the left, 1 2 3 4 in the centre, 8 9 10 on the right). Do not add rules like
that again. Omarchy renumbers workspaces into blocks on startup and each time a
monitor connects, so global rules conflict with it. You cannot turn that off
from user config.

## Keybindings

`hypr/bindings.lua` holds the bindings of this repo. Hyprland loads it after
Omarchy's own bindings, so a key that Omarchy leaves free needs nothing more
than an `o.bind` line. A key that Omarchy already uses needs an `hl.unbind`
line first, because a second binding for the same key does not replace the
first one.

There are two bindings at present:

| Key                 | Application | Note                                    |
|---------------------|-------------|-----------------------------------------|
| `Super + Shift + S` | Slack       | Omarchy uses this key for Google Maps   |
| `Super + Shift + T` | Todoist     | Free in Omarchy's defaults              |

Slack therefore takes its key with an `hl.unbind` first. Google Maps stays
available from the Omarchy menu.

Each binding gives `focus` as well as `launch`, which makes the key
launch-or-focus. The first press starts the application. A second press goes
to the window that is already open, in place of a second copy. Omarchy matches
the pattern against the class of the window and ignores case. To find the
class of a window:

```bash
hyprctl clients -j | jq -r '.[].class'
```

Both bindings name a desktop entry ID (`slack.desktop`, `todoist.desktop`) and
not a binary. `uwsm-app` accepts either one. The entry of each of these two
packages carries more than the name of the binary:

```
slack.desktop    /usr/bin/slack --gtk-version=3 -s %U
todoist.desktop  env DESKTOPINTEGRATION=false /usr/bin/todoist --no-sandbox %U
```

The entry ID leaves those flags with the package that owns them. A copy of the
flags in this repo would work today and go stale at the next update of the
package, and nothing would report the difference. Omarchy's own bindings name a
bare binary, which is right for an application whose entry adds nothing.

Note that `~/.config/hypr/bindings.conf` has no effect. Omarchy 4 moved this
configuration from `.conf` to Lua, and no file loads the old one. A binding
that lives only there is dead, and Hyprland gives no error for it. This repo
does not track that file. To see the bindings that are really live:

```bash
omarchy menu keybindings --print   # every binding, with its description
hyprctl binds                      # what Hyprland itself holds
```

## SSH

`~/.ssh/config` tells ssh to use the 1Password agent:

```
Host *
	IdentityAgent ~/.1password/agent.sock
```

With this setting, git-over-ssh and git signature operations work, and no
private key is on the disk.

This setting replaced an `export SSH_AUTH_SOCK=...` line in `.zshrc`. Commit
`b8ff26b` added that line, and commit `b3b3ad9` deleted it with the other zsh
files. `IdentityAgent` is better, because it limits the agent to ssh. The
environment variable gave the agent to all processes.

Note: ssh does not accept a configuration file that the group or other users
can write to. Git records only the executable bit. Therefore a new clone gives
mode 644. The `bootstrap` script sets mode 600. If you use `stow` directly, set
the mode yourself.

## Plugins

Omarchy has two kinds of shell plugin, and this repo treats them differently.

**First-party plugins** are part of the Omarchy package. You do not install
them. There are 37 of them on this system.

**Third-party plugins** are git clones in `~/.config/omarchy/plugins/`. This
repo does not track that directory, because each plugin is its own git repo.
`plugins.txt` records the id and the git URL of each one instead. `bootstrap`
reads that file and installs the plugins that are absent.

`shell.json` decides which plugins are on. A plugin is on when `shell.json`
refers to its id, either in `bar.layout` or in the `plugins` array. First-party
plugins that are not bar widgets are always on. This repo tracks `shell.json`,
so the on/off state of every plugin arrives with the other files. Only the code
of a third-party plugin is missing on a new machine, and `plugins.txt` supplies
that.

To add a plugin to this repo:

```bash
omarchy plugin add <git-url> --enable       # install it and switch it on
jq -r .id ~/.config/omarchy/plugins/<dir>/manifest.json
```

Put the id and the URL in `plugins.txt`. Then commit `plugins.txt` and the
`shell.json` change together.

Note: `omarchy-plugin-add` stops with an error when the plugin is already
installed. Therefore `bootstrap` tests for the directory of each plugin first.

## Setup scripts

`setup/` holds scripts that change the system and not `$HOME`. It is not a stow
package, and `bootstrap` never stows it.

There are three scripts at present.

`setup/lid-suspend` — makes a laptop suspend when you close the lid on external
power. Read **Sleep and the lid** below. On a machine that is not a laptop, the
script changes nothing.

`setup/splash` — gives the Curve colours to the boot splash, which includes the
prompt for the disk encryption passphrase, and to the login screen and the
shutdown icon. It uses `omarchy-theme-set-splash-colors`. Only the colours can
change: the logo is the Omarchy wordmark, which Omarchy draws in code. The
script does not build the initramfs again.

`setup/wallpaper` — the stow phase links the Curve wallpaper from the
`omarchy` package into `~/.config/omarchy/backgrounds/tokyo-night/`, which
adds it to the Omarchy background switcher (`Super+Ctrl+Space`). This script
then makes it the current background with `omarchy-theme-bg-set`. On a machine
whose theme is not tokyo-night, the script changes nothing.

These scripts change the system and can need root, so `bootstrap` runs a script
only when something changed. It makes a SHA-256 hash of the script. The hash
also covers each file next to the script whose name starts with the name of the
script, so a script and its assets are hashed together. A change to either
one causes a new run. `bootstrap` keeps the hash of the last good run in
`.state/`. `.gitignore` excludes that directory, because the hash describes the
machine and not the repo. A new machine has no `.state/`, so each script runs
one time.

Run the scripts again when nothing changed:

```bash
./bootstrap --force-setup
```

Start `./bootstrap` from a terminal. The scripts need a password for sudo, and
`bootstrap` asks for it before the first script starts. A pipe or a scheduled
job has no terminal. Such a run reports that it cannot ask for a password, and
it makes no change.

To change the colours of the start-up screen, edit them in `setup/splash`. Then
run `./bootstrap`.

Omarchy puts the colours of the theme back each time that the theme changes.
The `omarchy` package therefore stows two hooks that run `setup/splash` again:
`hooks/theme-set.d/splash.hook` after a theme change, and
`hooks/post-update.d/splash.hook` after `omarchy update`. The script does
nothing when the colours are already correct.

The boot splash draws only when the initramfs contains the `omarchy-splash`
hook. An older installation can still start with Plymouth, because an old
`/etc/mkinitcpio.conf.d/omarchy_hooks.conf` replaces the list of hooks. Look for
`omarchy_hooks.conf.pacnew` next to that file.

### Sleep and the lid

Omarchy suspends a laptop when you close the lid on battery, but not on
external power. Its file `/etc/systemd/logind.conf.d/30-lid-external-power.conf`
sets `HandleLidSwitchExternalPower=ignore`. The reason is a docked laptop: an
external display can drop out for a moment, and logind then suspends a machine
that is in use. The result is that a laptop that only charges stays awake with
its lid shut.

`setup/lid-suspend` writes `90-lid-suspend.conf` in the same directory. logind
uses the last value that it reads, so this file wins. Do not edit Omarchy's
file, because it belongs to the `omarchy-settings` package.

| Lid closed               | Omarchy's default | With this repo |
|--------------------------|-------------------|----------------|
| On battery               | Suspends          | Suspends       |
| On external power        | Stays awake       | Suspends       |
| With an external display | Stays awake       | Stays awake    |

The last row has a risk, which is the one that Omarchy's file prevents. If the
external display drops out while the lid is closed, the laptop can suspend. If
this occurs on a dock, remove the file:

```bash
sudo rm /etc/systemd/logind.conf.d/90-lid-suspend.conf
sudo systemctl reload systemd-logind    # do not restart it: that ends the session
```

To make sure that sleep works, close the lid for two minutes, open it, and run:

```bash
busctl get-property org.freedesktop.login1 /org/freedesktop/login1 \
  org.freedesktop.login1.Manager HandleLidSwitchExternalPower    # s "suspend"
journalctl -b | grep -E 'Lid (closed|opened)|PM: suspend'
cat /sys/power/suspend_stats/{success,fail,last_hw_sleep}
```

`last_hw_sleep` is the time, in microseconds, that the hardware was in its
deepest sleep state during the last suspend. It must be near to the full time
that the lid was closed. A value of 0 means that the laptop suspended but did
not save much power. On the ThinkPad (21DC), a test on battery on 2026-12-13
gave 134 seconds of a 139-second suspend.

## What this repo does not contain

- **Secrets and application data** — browser profiles, `1Password/`, `gh/`,
  `k9s/`, and cloud credentials. The `ssh` package contains `config` only.
  `.gitignore` excludes all other files in `~/.ssh`. Therefore you cannot
  commit a private key by accident.
- **`~/.config/omarchy/current/`** — Omarchy makes these symbolic links again
  each time that you run `omarchy theme set`.
- **`~/.config/omarchy/plugins/`** — each third-party plugin is its own git
  repo. `plugins.txt` records the git URL of each one, and `bootstrap` installs
  them.
- **`.state/`** — the hash of the last good run of each script in `setup/`. It
  describes this machine, so a new machine runs each script one time.
- **`*.bak` and `*.omarchy-upgrade-to-*.bak`** — backup files from Omarchy.
  Their names contain a date and a time. See `.gitignore`.
- **`~/.config/hypr/bindings.conf`, `hyprland.conf` and the other `.conf`
  files in `~/.config/hypr/`** — Omarchy 4 moved this configuration to Lua. No
  file loads them, so a setting in one has no effect. The live files are
  `hyprland.lua` and what it requires. See the **Keybindings** section.
- **`~/.config/hypr/hyprlock.conf` and `hypridle.conf`** — Omarchy 4 does not
  use these files. The `hyprlock` and `hypridle` programs are not installed on
  this system. Quickshell locks the screen with `omarchy-shell lock lock`. The
  idle times are the `idle.lock` and `idle.screensaver` values in `shell.json`.

## Branding

The About art and the screensaver art are UTF-8 braille characters, not images.
Therefore git shows the differences between two versions correctly.

`omarchy branding about image` reads a PNG file or an SVG file. It sends the
file to `omarchy-transcode-ascii` with a width of 54 columns and a height of 26
rows. Then it writes the result.

```bash
omarchy branding about image        # make the art again from an image file
omarchy branding about text         # edit the art directly
omarchy branding about reset        # put back the default art from Omarchy
```

`omarchy branding screensaver` has the same three commands.

## History

Commit `b3b3ad9` deleted the previous configuration for Ubuntu and GNOME. That
configuration used powerline, terminator, zsh, and Test Kitchen CI. This repo
did not move those files to Omarchy. To read them, examine commit `b8ff26b`.
That commit is the last commit before the deletion.
