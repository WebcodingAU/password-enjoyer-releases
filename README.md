# PasswordEnjoyer

A password manager for Windows, macOS and Linux: passwords, passkeys, 2FA codes and SSH keys, end-to-end encrypted,
with an optional encrypted sync through your own Supabase project. This repository only holds the installers and the
automatic updates; installed copies update themselves from here.

## Install

From [the latest release](https://github.com/WebcodingAU/password-enjoyer-releases/releases/latest):

- **Windows:** `PasswordEnjoyer-win-Setup.exe`. Installs for your user only (no admin). SmartScreen may ask once:
  More info → Run anyway.
- **macOS (Apple silicon):** `PasswordEnjoyer-osx-Portable.zip`. Unzip, move PasswordEnjoyer to Applications, then
  right-click → Open the first time (the app is signed ad hoc, not by an Apple developer account).
- **Linux (x64):** `PasswordEnjoyer.AppImage`. `chmod +x PasswordEnjoyer.AppImage`, then run it. On Ubuntu 23.10 and
  later, AppArmor blocks Chromium's sandbox in AppImages; add this profile once (as root) or the app won't start:

  ```sh
  printf '%s\n' 'abi <abi/4.0>,' 'include <tunables/global>' 'profile passwordenjoyer /tmp/.mount_Passwo*/usr/bin/PasswordEnjoyer flags=(unconfined) {' '  userns,' '}' | sudo tee /etc/apparmor.d/passwordenjoyer
  sudo apparmor_parser -r /etc/apparmor.d/passwordenjoyer
  ```

Autofill in the browser comes from the PasswordEnjoyer extension for Chrome and Edge, which unlocks and locks
together with the app.
