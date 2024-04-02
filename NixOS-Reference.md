[Old notes page](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/wiki/NixOS-Adventures) - may go back to one day :)

# Helpful commands

## Build, activate, and set new configuration to boot default
### Using the default /etc/nixos/configuration.nix
```bash
sudo nixos-rebuild
```

### Using a configuration in a non-standard repository (the config WILL NEED TO POINT TO A hardware-configuration.nix IN A CORRECT PATH!)
```bash
sudo nixos-rebuild switch -I nixos-config=path/to/file
```

### Building
#### Changing bootloader
If changing bootloader, make sure to run the following before triggering a rebuild:
```bash
export NIXOS_INSTALL_BOOTLOADER=1
```

## Clean nix store
```bash
nix-store --gc
```

## Troubleshooting
After changing the systems hostname, if a chromium reports some type of error of the "process being in use by another computer" (chromium did this after changing the hostname of my NixOS box) then all you have to do it delete the `SingletonLock` file in `~/.config/chromium`:
```bash
rm ~/.confg/chromium/SingletonLock
```

If a flake.nix is in a github repo, and you try to run it but it says a file is not found, it means the file must be tracked by Git before you can use it :) https://github.com/NixOS/nix/issues/6642 

# Good references
## General references
- https://nixos.wiki/wiki/Flakes - Introduction to flakes
- https://nixos-and-flakes.thiscute.world/preface - Good guide to using flakes and home-manager
- https://nixos.wiki/wiki/Nvidia - Nvidia go burr

# Sources
- https://nixos.wiki/wiki/Storage_optimization
- https://nixos.wiki/wiki/Nixos-rebuild