# Personal CLI tools

A collection of small command-line helpers for Git, Docker, networking, macOS,
AWS, TLS, and QR codes. Many tools target macOS; check each tool's requirements.

## License

This project is licensed under the Apache License, Version 2.0. See [LICENSE](LICENSE)
for the complete terms, including the warranty disclaimer and limitation of liability.

## Tools

### Backups

- `backup-home-dot` — Archive home dotfiles to `~/.home-dot.tgz`; optionally copy to
  `HOME_DOT_CLOUD_DIR`. Requires macOS/BSD tools. Edit exclusion lists at the head of
  the script to customize paths, directory names, and file patterns. Prunes known
  caches, temporary installs, runtimes, and `CACHEDIR.TAG` directories before scanning.
  Excludes shell histories, AWS credential caches, and SQLite databases with their
  sidecars; this is not a database/state backup. The `*.db` rules also exclude
  non-SQLite files with those suffixes. Settings, custom skills, and conversations
  remain eligible. Skips sockets, large files, and heavy directories (tunable via
  `HOME_DOT_MAX_FILE_MB`, `HOME_DOT_MAX_DIR_MB`, `HOME_DOT_MAX_DIR_FILES`).
  Records exclusions in `~/.home-dot.skipped.txt`; pruned contents are not sized.
  `--dry-run` uses temporary files only, without manifests, saved report, or archive.
  Normal runs use `brew bundle dump` and write VS Code/uv manifests to
  `~/.config/home-dot/`. Replaces the local archive atomically only after tar succeeds;
  new archives are owner-readable/writable only. Cloud copies are not atomic.
  Archives may contain secrets (SSH keys, tokens); protect and review them.
- `checksum` — Create or verify SHA-256 manifests for a directory; asks before replacing an existing manifest.

### Docker

- `docker` — Forward arguments to Docker; optionally start a Podman machine.
- `docker-compose` — Forward arguments to `docker compose`.
- `docker-compose-rebuild` — Stop, rebuild, and restart the current Compose project.
- `docker-prune` — Stop the current Compose project and prune unused Docker data, including volumes.
- `docker-quit` — Stop all running containers; optionally stop a Podman machine.
- `dps` — List containers with names, IDs, images, and commands.
- `dsh` — Open a shell in a running container, or remove and recreate one.
- `ecr-login` — Log Docker into the current AWS account's ECR registry.

### Git

- `git-delete-branches` — Fetch/prune remotes and offer to force-delete gone branches.
- `git-pull-main` — Switch to `main` and pull.
- `git-pull-recursive` — Pull repositories found below the current directory.
- `git-tags` — Describe the current commit using its nearest tag.
- `git-web` — Open the current branch and subdirectory on the origin remote.

### macOS and networking

- `darkwake-log` — Show recent macOS DarkWake log entries (default: 256).
- `ifconfig-active` — Show details for active network interfaces.
- `lightbox` — Open a warm, adjustable screen-light page in the default app.
- `make-data-file` — Create a zero-filled or random test data file in a directory.
- `myip` — Show public IPv4 and IPv6 addresses using ipify over HTTPS.
- `nosleep-on-acpower` — Keep the computer awake on AC power. Uses:
   - Allowing an external monitor to remain off at night (no sleep = no wakeup)
   - For long running jobs
   - To ensure all apps are current (Slack, Teams, Outlook, etc)
- `o` — Open files with CotEditor or MacDown 3000, with system-app fallbacks.
- `opencode` — Find and launch an installed OpenCode CLI.
- `reset-onedrive` — Run OneDrive's bundled reset script after interactive confirmation; unsynced local changes may be lost.
- `review-macos-customizations` — List non-Apple loaded kernel extensions and launchd jobs.
- `set-outlook-mailto` — Set Outlook as the `mailto:` handler (macOS ARM64 binary).
- `watts` — Measure power usage through AppleSMC (macOS ARM64 binary).
- `install-macdown3000-github-dark-dimmed` - Adds the GH dark dimmed theme to MacDown 3000

### QR codes

- `qr-create` — Create a QR PNG from text; `--dark` uses white on black.
- `qr-decode` — Decode QR codes from image files and print their contents.
- `qr-wifi` — Create a Wi-Fi QR PNG; replaces the prior image for the same SSID.

### TLS

- `test-ciphers` — Test TLS cipher support on a specified host and port.
- `tlsconnect` — Show TLS handshake details without certificate blocks.
- `tlsconnect-decode` — Decode and summarize a server's certificate chain.
- `tlsconnect-rootca` — Extract the chain's final certificate and copy it to clipboard.

### Media

- `mp4-to-gif` — Convert an MP4 to a 10 FPS, 320 px-wide GIF using ffmpeg; optionally
  optimizes with gifsicle and asks before replacing an existing output.

### DNS

- `digs` — Run `dig` with concise answer output.

## Notes

- Use `--help` where supported. External dependencies vary by tool.
- `qr-wifi` creates an image containing Wi-Fi credentials; protect or delete it
  when no longer needed.
- `myip` sends requests to ipify. `ecr-login` uses your active AWS identity.
- `docker-prune`, `docker-quit`, `dsh`, and `git-delete-branches` can remove or
  stop resources. Review each command before use.
- `reset-onedrive` can discard unsynced local changes; verify important files in the cloud before running it.
- `make-data-file` writes or replaces `testSIZE.bin` in the selected directory.
- Run `test-ciphers` only against systems you are authorized to test.


## MACOS Life Hacks

Various little hacks to make my life easier

### Safari

Keyboard Shortcut Tweaks
1. Open System Settings > Keyboard > Keyboard Shortcuts > App Shortcuts
2. Safari.app   | ⌘W | Close Tab
3. Safari.app   | ⌘B | Show Bookmarks
4. Safari.app   | ⌘B | Hide Bookmarks

Open Safari without prior open tab history
* Ensure Safari is not running (quit)
* Hold the shift key when you click on the Safari icon to launch it


### Homebrew Packages
```
# Install Homebrew
https://brew.sh

# General Utilities
brew install coreutils findutils gnu-sed gnu-tar gnu-getopt gnu-indent gawk grep jq \
  qrencode tcptraceroute wget make git glow hey iredis iterm2 nano nanorc

# AWS
brew install --cask session-manager-plugin
brew install awscli amazon-ecs-cli

# Languages
brew install go
brew install python python-tk uv
brew install openjdk maven jmeter
brew install node yarn

# Misc CLI
go install github.com/segmentio/ksuid/cmd/ksuid@latest

# Docker (Podman)
sudo softwareupdate --install-rosetta
brew install podman podman-desktop
podman machine init  # one time initialization
brew install docker docker-compose docker-buildx docker-credential-helper
```