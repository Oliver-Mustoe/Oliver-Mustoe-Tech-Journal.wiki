[Old notes page](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/wiki/NixOS-Adventures) - may go back to one day :)

# Helpful commands

### Build, activate, and set new configuration to boot default
#### Using the default /etc/nixos/configuration.nix
```bash
sudo nixos-rebuild
```

#### Using a configuration in a non-standard repository (the config WILL NEED TO POINT TO A hardware-configuration.nix IN A CORRECT PATH!)
```bash
sudo nixos-rebuild switch -I nixos-config=path/to/file
```

#### Use a flake in a non-standard directory
```bash
sudo nixos-rebuild switch --flake ./nixos-config/
```

#### Building
##### Changing bootloader
If changing bootloader, make sure to run the following before triggering a rebuild:
```bash
export NIXOS_INSTALL_BOOTLOADER=1
```

### Clean nix store
```bash
nix-store --gc
```

### Troubleshooting
##### Chromium
After changing the systems hostname, if a chromium reports some type of error of the "process being in use by another computer" (chromium did this after changing the hostname of my NixOS box) then all you have to do it delete the `SingletonLock` file in `~/.config/chromium`:
```bash
rm ~/.confg/chromium/SingletonLock
```

##### Flake issues with not finding things
If a flake.nix is in a github repo, and you try to run it but it says a file is not found, it means the file must be tracked by Git before you can use it :) https://github.com/NixOS/nix/issues/6642.

##### Bootloader baffoonery
If your getting errors with bootloader switches, troubleshoot the following:
1. Ensure that you have a compatible firmware (GRUB needs UEFI, and systemd-boot is needed for BIOS BuT can run on UEFI)
2. As per [“could not find any previously installed systemd-boot”](https://discourse.nixos.org/t/could-not-find-any-previously-installed-systemd-boot/15627), remount the /boot drive (check /boot with `lsblk`)

##### WireGuard wackiness
If trying to use WireGuard without using it in the Nix way, make sure that your firewall actually lets it thru as WireGuard seemingly cant access it :).

# Good references
### General references - references that are for using NixOS or Nix in general
- https://nix.dev/ - Good general guide for nix activities (especially with nix-shell!)
- https://nixos.wiki/wiki/Flakes - Introduction to flakes
- https://nixos-and-flakes.thiscute.world/preface - Good guide to using flakes and home-manager
- https://nixos.wiki/wiki/Nvidia - Nvidia go burr
- https://ryantm.github.io/nixpkgs/#preface - nixpkgs deep dive
- https://nixos.org/manual/nixos/stable/#ch-development - modify and extend nixos

### Nix language references - specifically only about Nix as a functional programming language
- https://learnxinyminutes.com/docs/nix/

### As a server - How to use NixOS as a server
- https://leanpub.com/nixos-in-production - production go burr

### GNOME tweakin - Purely for configuring GNOME as your DM
- https://determinate.systems/posts/declarative-gnome-configuration-with-nixos/
- https://gitlab.com/engmark/root/-/blob/master/configuration.nix

### Searches - Websites that allow you to search various Nix or NixOS items
- https://search.nixos.org/packages - Nixos packages and options
- https://noogle.dev/ - Nix options
- https://home-manager-options.extranix.com/ - Home manager options
- https://www.nixhub.io/ - Packages on NixOS (really granular with with different package versions and the github releases they came in!)

# Reading list
Below is what I am currently planning on reading regarding Nix/NixOS

1. https://nixos.org/guides/nix-pills/ - An older introduction into the Nix, want to get a solid base in Nix and then jump more into NixOS details
1. https://nixos-and-flakes.thiscute.world/preface - Have repeadetly read the beginning of this, but I want to make a concentrated effort to get through the whole thing at least once
1. https://nixos.org/manual/nixos/stable/#ch-development - Have read some of this but I want to like fully read it with the knowledge of Nix and see if I can start almost porting system admin stacks (like ELK) to NixOS easily in a module. I may put something before this as I go.

# Sources used for my made docs
- https://nixos.wiki/wiki/Storage_optimization
- https://nixos.wiki/wiki/Nixos-rebuild