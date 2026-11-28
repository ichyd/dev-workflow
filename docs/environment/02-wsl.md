# Set up WSL 2 (Windows)

**Goal:** run a Linux distribution on Windows so Docker and dev containers work the same way they do on Linux.

Linux users: skip this page.

## Prerequisites

- Windows 10 version 2004 or later, or Windows 11
- Administrator rights
- Virtualization enabled in BIOS/UEFI

## Steps

1. Open PowerShell as Administrator and install WSL with the default Ubuntu distribution:

   ```powershell
   wsl --install
   ```

2. Restart Windows when prompted.
3. Open **Ubuntu** from the Start menu. Create a Linux username and password when prompted. These are separate from your
   Windows account.
4. Update the distribution:

   ```bash
   sudo apt update && sudo apt upgrade -y
   ```

5. Create a folder for code inside the Linux file system:

   ```bash
   mkdir -p ~/src
   ```

## Verify

In PowerShell:

```powershell
wsl --list --verbose
```

The output lists your distribution with `VERSION` `2`. If it shows `1`, run `wsl --set-version Ubuntu 2`.

## Keep code in the Linux file system

Clone repositories into `~/src` inside WSL, not under `/mnt/c/...`. Files under `/mnt/c` live on the Windows file
system and are much slower to read from Linux, which makes builds and dev containers slow.

Open the WSL folder from Windows Explorer at `\\wsl$\Ubuntu\home\<user>\src` when you need it.

## Common mistakes

- **Cloning into `C:\Users\...`.** Clone inside WSL instead.
- **Running WSL 1.** Dev containers require WSL 2.
- **Confusing Windows and Linux users.** `sudo` asks for the Linux password, not the Windows one.

## Next

[Docker basics](03-docker-basics.md)
