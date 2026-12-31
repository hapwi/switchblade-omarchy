# Omarchy for Switchblade

Search for Omarchy actions from [Switchblade](https://anoma.ly/switchblade/) on Linux. Type **Screenshot**, **Toggle Nightlight**, or **Update System** to go straight to an action. Search for **Omarchy Menu** to browse categories.

## Install

Use an Omarchy desktop with the `switchblade` command available on your desktop session’s PATH. The extension uses Omarchy’s existing tools and requires no compiler.

```sh
switchblade ext install github:hapwi/switchblade-omarchy
```

Review the listed programs before accepting. Restart Switchblade if the commands don’t appear. The installer downloads the manifest from the [latest GitHub release](https://github.com/hapwi/switchblade-omarchy/releases/latest). You can also install a particular release by appending its tag, for example `@v1.0.0`.

If you use an AppImage, make it executable and put a link named `switchblade` in a directory on your desktop’s PATH. For example, if you keep it in `~/Applications` and have no existing `switchblade` command, run

```sh
chmod +x ~/Applications/Switchblade.AppImage
mkdir -p ~/.local/bin
ln -s ~/Applications/Switchblade.AppImage ~/.local/bin/switchblade
```

## What you can do

| Search | Actions |
| --- | --- |
| Appearance | Pick a theme or change the background |
| Capture | Take a screenshot, extract text, scan a QR code or pick a color |
| Toggle | Change animations, nightlight, the bar or notification silencing |
| Setup | Open configuration or configure Git |
| Install | Find packages and AUR packages or install a web app |
| Hardware | Restart audio, Bluetooth or Wi-Fi |
| Maintenance | Update firmware or restart the shell |
| Learn | Find keybindings, the Omarchy manual and the Hyprland wiki |

The extension opens filtered searches for categories. Some actions use Omarchy’s own pickers or a terminal. Commands run with your account’s permissions. Toggles and service restarts can take effect immediately. The extension leaves your Hyprland shortcuts alone.

## Updates and removal

**Update System** launches Omarchy’s operating system updater. **Update Omarchy Plugin** runs the GitHub install command again in a terminal. You can also rerun the command above. Restart Switchblade to reload the manifest.

To uninstall, run `switchblade ext remove omarchy` and restart Switchblade.

## Local development

The release is a standalone [switchblade.toml](switchblade.toml). Validate a checkout with `switchblade ext validate "$PWD"` and install it with `switchblade ext install "$PWD"`.

For individual theme commands, the optional local profile uses Python 3 and the themes installed on your machine. Run these commands from a checkout and keep it in place. This replaces the standard profile under the same extension ID.

```sh
./prepare
switchblade ext install "${XDG_DATA_HOME:-$HOME/.local/share}/switchblade/omarchy"
```

In the local profile, **Update Omarchy Plugin** uses the checkout’s `update` script. It requires the Source CLI, a clean main branch tracking Source, gum, jq and systemd. After confirmation it pulls the branch, backs up the installed files, rebuilds the local profile, accepts the updated extension permissions and restarts a running Switchblade. Use this only with a checkout you trust.

## License

[MIT](LICENSE). An independent community extension for Omarchy and Switchblade.

## Contributing

The [GitHub repository](https://github.com/hapwi/switchblade-omarchy) is the release upstream. [TanStack Source](https://source.tanstack.com/@hapwi/omarchy-switchblade) follows GitHub’s main branch through GitHub sync. To use the local profile with its updater, clone the synced repository with `src repo clone hapwi/omarchy-switchblade`.

The install command follows GitHub releases. After changing commands, validate the manifest and attach the standalone `switchblade.toml` to the new release. A push to main alone does not change what the installer downloads.
