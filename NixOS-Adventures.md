![upload_505fa8caf500683c8a5953377a3af15a](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/assets/71083461/54245887-2e39-40d1-ab97-d6944a73536c)

Recently I have been enjoying [NixOS](https://https://nixos.org/) and below details my chronicles with using it

# Why am I testing with it?
I always love having fun with random distros - but NixOS has a really cool twist. NixOS makes "reproducible, declarative and reliable systems" according to it's sales pitch, and while the idea to be able to make systems that are all these things seem like a pipe dream - I was intrigued. So far my usage has lived up to the hype!

# Basics (as I understand it!)
FOLLOWING IS IN JOURNAL FORMATTING - check the '[Info](#Info)' section for just raw findings/reference
## configuration.nix
NixOS uses the Nix package manager and makes heavy use of the Nix coding language. The basic is that you have a file in `/etc/nixos/configuration.nix` that contains all of the configurations needed to make your system:
![image](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/assets/71083461/c3b66915-ba62-4d9e-9573-4d4e24dd6a85)

This file is EXTREMLY powerful and is the recommended primary way to edit the operating system by adding packages under `enviroment.systemPackages` - my current usage below:
![image](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/assets/71083461/69c28722-31c9-4704-95bd-b926cda44111)

I am stilling very much a beginner in reading the Nix language, but I see it that the `enviroment` above is the package/library and that `systemPackages` is like a sub-function that allows certain things to happen. The `with pkgs;` just saves having to put `pkgs` before each of my packages and the brackets define the array of packages I want that it will query the Nixpkg store for.

A great resource for searching for what packages are native and what each of the configuration options means/what is available is search.nixos.org (use the above filters to specify either the sub-function I described above or packages:)
![image](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/assets/71083461/dcee2adf-9a31-4971-bca9-02092f2bf267)

After settings up a config (which I have mostly done through google) you can set the config with:
```bash
sudo nixos-rebuild switch
```

Which will immediately apply your results AND make it the boot. `sudo nixos-rebuild test` should apply it but not make it boot - it still seems to make it boot for me but I haven't really tested it much. I SHOULD ALSO NOTE THAT WHEN TRANSFERING CONFIGS REMEMBER TO EDIT THE USERS PROPERLY - IN SIMPLE TERMS HAVE THE USERNAME OF THE USER ON THE MACHINE IN THE CONFIG WHEN SWAPPING CONFIGS BETWEEN SYSTEMS FOR IT NOT TO BREAK!!! < Explore user management more in nix.

Apparently `nixos-rebuild` can be used to set configs to remote systems, to quote [nixos.wiki](https://nixos.wiki/wiki/Nixos-rebuild):
> nixos-rebuild can also be used to build and deploy system configurations on remote hosts via SSH. To use a remote host to build your system and deploy it on the current host, use:
> 
> `# nixos-rebuild --build-host user@example.com switch`
> 
> To build the system locally and deploy it on a remote host, use:
> 
> `$ nixos-rebuild --target-host user@example.com switch`
> 
> Note that this will often require using a different configuration than the one in /etc/nixos. See the **Specifying a different configuration location section** for details. --build-host and --target-host can be used simultaneously, even with different hosts.

AND the specification that will prob be needed:
> By default, nixos-rebuild builds the configuration in the file specified by the nixos-config field in the NIX_PATH environment variable, which is set to /etc/nixos/configuration.nix by default. This can be overwritten with:
> 
> `# nixos-rebuild switch -I nixos-config=path/to/configuration.nix`

I have not tested this option in NixOS **BUT** I hope to soon as this could **REALLY** give a reason to use NixOS as a server. It would be super sick to build a NixOS config > deploy it onto a remote machine > $profit. The other way around **ALSO** seems interesting where you could have a central NixOS server that you can pull configs from almost like a FOG server with images????? This REQUIRES some testing!

## Nix
Nix as a language and it's used with reproducable and reporducable shell enviros is something I have used VERY minimally. The most I currently use it for is `nix-shell`. 

`nix-shell` allows you to use any program available in Nix **WITHOUT INSTALLING IT PERMANETLY ON THE SYSTEM.** This is incredibly useful for common one-offs (like `git` or `curl`) and can be used to make dev enviroments aswell (working on learning this as you read!)

To start a ad-hoc enviro with `nix-shell` use the following syntax:
```bash
nix-shell -p <PACKAGES>
```

You can even add the `--run` flag to run a flag in the enviro!

Then you can cleanup with `nix-collect-garbage`

# Wanted TODOS
- Explore how to make dev enviros
- Explore user management in NixOS
- Explore remote application of the config file

# Info
Following is specifications/syntax for various Nix things I think to be important in a fast and readable way.
## configuration.nix
**LOCATION:**  
- `/etc/nixos/configuration.nix`

**COMMON CONFIGURATION FUNCTIONS:**
- `enviroment.systemPackages` - specifies an array of packages to install onto the system

**COMMON CONFIGURATION SYNTAX:**
- `with <KEY>; [<VALUES>]` - specifies an array of values that would start in a `KEY.VALUE` format in a way as to not have to put `KEY` before each one. IT SHOULD BE NOTED I DO NOT CURRENTLY KNOW WHAT THE CORRECT NAME WOULD BE FOR THE KEY AND VALUE IN NIX SYNTAX!!!

## nix-shell
**SYNTAX:**  
- `nix-shell <FLAGS>`

**FLAGS:**
- `-p <PACKAGES>` - specifies what packages you want in the shell
- `--run '<COMMANDS>'` - specifies what commands you what to run in the enviro

## nixos-rebuild
**SYNTAX:**  
- `sudo nixos-rebuild <OPTION>`

**FLAGS/OPTIONS:**
- `switch` - apply the current `configuration.nix` file AND make it boot default
- `test` - apply the current `configuration.nix` file AND DON'T make it boot default
<!---
// Syntax for command entries in info
## <COMMAND>
**SYNTAX:**  
- `<SYNTAX>`

**FLAGS:**
- `<FLAG>`
-->

# Important links
- [My current config files I am messing around with in VMs](https://github.com/Oliver-Mustoe/oliver-dotfiles)
    - dotfiles may sometimes go private as I test something that I think would be stupid to have public facing :)
- [NixOS official docs](https://https://nixos.org/manual/nixos/stable/index.html#preface)
- [NixOS beginner tutorials](https://nix.dev/tutorials/)
- [NixOS searching](https://search.nixos.org)