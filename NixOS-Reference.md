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

# Sources
- https://nixos.wiki/wiki/Storage_optimization
- https://nixos.wiki/wiki/Nixos-rebuild