---
title: "Nix (Package) 📦"
tags: nix package config
toc: true
---
> A package manager that installs software in /nix/store that you can use alongside your linux distribution - [Home](https://nix.dev/manual/nix/2.28/command-ref/new-cli/nix.html) / [ChatGPT](https://chatgpt.com/share/6974a2a5-5b6c-800d-8fe3-f1fb83ed44a8)

<link rel="shortcut icon" href="https://nix.dev/_static/favicon.png" type="image/x-icon" />

| Host | [chezmoi]({% post_url 2026-02-01-config-chezmoi %}) | [home-manager](#using-home-manager--) |[ nix-shell](#using-nix-shell-) | Notes |
| ---  | --- | --- | --- |
| [huv]({% post_url 2021-07-18-laptop-huawei-matebook-14 %})                | 🏡 | 📦 | 🐚  | DEV usage |
| [pocket]({% post_url 2026-06-27-mini-laptop-hardware-FR-GPD-Pocket-3 %})  | ? | ? |  | | 
| [lab]({% post_url 2020-07-25-homelab %})                                  | 🏡 | 📦 | 🐚  | $HOME shared |
| [nas]({% post_url 2019-04-10-ansible-nas %})                              | ❌ |  |  |  |
| [pi5]({% post_url 2026-06-21-hardware-raspberry-pi5 %})                   | |  |  |  | 

**see also**  
[mise vs direnv vs nix](https://chatgpt.com/share/6a897f37-741c-83eb-af88-5e0084ac49cb)
- [mise](https://mise.jdx.dev/) / [HN](https://news.ycombinator.com/item?id=48038864) - some people recommend _mise_ as simpler alternative to nix for devenv configuration.
  - [	Fnox, a secret manager that pairs well with mise ](https://news.ycombinator.com/item?id=45722931)
- [direnv ](https://chatgpt.com/share/69d376f2-a164-8385-a38e-7ce10cb40b6a) a workflow tool that automatically loads and unloads development environments when you enter or leave a directory—commonly used together with Nix to manage reproducible dev setups.

# Install 📥

<div class="encart blue" markdown="1">

[**Pick your pills _--daemon/--no-daemon_ **](https://chatgpt.com/share/6974a2a5-5b6c-800d-8fe3-f1fb83ed44a8)

Whatever the choice
- The installer require to create [`/nix` at root](https://chatgpt.com/share/6974a5e4-f018-800d-90e0-624f401b835a) by a **privileged user**
    - it makes tools host dependant (vs [One $HOME to rule them all]({% post_url 2025-11-24-network-share-home-folder %}) )

The difference is that multi-user mode, there is a daemon running that take
care of managing the `/nix` folder, whereas there is no daemon in single user.

In both case, there is no requirement for calling `nix` with sudo afterward. 

[**There isn't an in-place switch to single-user mode**](https://chatgpt.com/share/6a6def02-c96c-83eb-9a8f-c8d2a12f89d4). The supported approach is to [uninstall the daemon](https://nix.dev/manual/nix/2.35/installation/uninstall.html) installation and reinstall Nix in single-user mode.
</div>

At this point, there is not much difference between [_Hombrew_]({% post_url 2026-01-24-package-homebrew %}) requirement and _Nix_, except that:
- [homebrew is thought mono-user first](https://chatgpt.com/share/6974bbbf-bae4-800d-8442-514488c80704) - and you have to share your one user repos with others
- Nix + daemon fills like a lot less messy approach
- Nix philosphy/power is now reachable: you can start using [profile](#using-profile) like _Homebrew_ packages and climb to [Flakes](#using-flakes-recommended) latter on.

```bash
$ sh <(curl -L https://nixos.org/nix/install) --no-daemon
```

## Root Access

`--no-daemon` - is quite straighforward in operation (see below).  
`--daemon` - is more involved, since it has to setup the daemon. 

<details markdown="1">
<summary>Root Access Details</summary>
{% highlight bash %}
$ sh <(curl -L https://nixos.org/nix/install) --no-daemon
Note: a multi-user installation is possible. See https://nix.dev/manual/nix/stable/installation/installing-binary.html#multi-user-installation
performing a single-user installation of Nix...
directory /nix does not exist; creating it by running 'mkdir -m 0755 /nix && chown yves /nix' using sudo
[sudo] password for yves:        
copying Nix to /nix/store................................................................
installing 'nix-2.33.1'
building '/nix/store/v3qb5sdzsj351fsia196zrsfjpz8ksd3-user-environment.drv'...
unpacking 1 channels...
modifying /home/yves/.profile...
placing /home/yves/.config/fish/conf.d/nix.fish...

Installation finished!  To ensure that the necessary environment
variables are set, either log in again, or type

  . /home/yves/.nix-profile/etc/profile.d/nix.fish

in your shell.
{% endhighlight %}
</details>

## daemon

{% highlight bash %}
$ sudo systemctl stop nix-daemon
{% endhighlight %}

## `/nix`

<div class="encart orange" markdown="1">
Move /nix via a mount, never via a symlink  
(it can be a bind mount to redirect toward an other filesytem folder)
</div>

Nix require to be located at `/nix`. Things to consider is that as package are downloaded the `/nix` folder will consume more space.
So it may be wise to locate it on its own partition (not on `/`)

The [recommended way](https://chatgpt.com/share/69935fac-4e0c-800d-aa68-27de3abe706a) to do that is to dedicate a partion and use a bind mount

<div class="encart red" markdown="1">
**But when doing so + using root nix-dameon** you break the system (dameon won't start automatically):
The nix systemd unit files are symlinks that point into the /nix partition — and systemd needs to load them before /nix is mounted. This is a deterministic boot race that fails every time.

Simple fix is to replace the symlink by a copy of the file for:
/etc/systemd/system/nix-daemon.service  → /nix/var/nix/profiles/default/lib/systemd/system/nix-daemon.service
                                            → /nix/store/j6k7…-nix-2.33.1/lib/systemd/system/nix-daemon.service
/etc/systemd/system/nix-daemon.socket

But you have to update them each time nix is upgraded.  
see bin/fix-nix-daemon.sh for a custom script doing so.
</div>

# [Package Install ⮺](https://chatgpt.com/share/6974d688-4890-800d-b862-c5c8c0c596d7)

Taking zig as an example

The modern, recommended way:  
✔ Enable [Flakes](#using-flakes--%EF%B8%8F)  
✔ Use [nix profile](#using-profile-) for packages  
✔ Use `nix develop` for projects ([Flakes](#using-flakes-recommended))  
✔ Use [Home Manager](#using-home-manager--) (optionally with NixOS)  
\- Avoid channels and [nix-env](#using-nix-env)  

## Using profile 👤

<div class="encart green" markdown="1">
This is similar to other package manager and can be thought as a replacement for brew/apt/etc... but for **user only**
</div>

<div class="encart orange" markdown="1">
profile need to be enabled
  
{% highlight bash %}
$ mkdir -p ~/.config/nix
$ echo "experimental-features = nix-command flakes" >> ~/.config/nix/nix.conf
# Restart your shell again
{% endhighlight %}
</div>

Usage

{% highlight bash %}
# install package permanently to user profil
$ nix profile add nixpkgs#zig

# list installed package
$ nix profile list

# remove
$ nix profile remove zig

# upgrade
$ nix profile upgrade '.*'

# search
$ nix search nixpkgs firefox
{% endhighlight %}

## Using nix-shell 🐚

This can be used as alternative to nix [Flakes](#using-flakes-recommended), even when flakes are the recommended options:
- In a similary way to flakes, complex setup can be put into [`shell.nix`](https://github.com/yduf/CUDA-Marker/blob/master/shell.nix) files and
invoked with `$ nix-shell` commands. 
- Contrary to flakes it avoid copying and hashing the folder, which may be a burden for massive repos.

It also can be used to create **temporary environment** in one command line.

This is useful if you just want to try Zig without permanently installing it
- This will drop you into a shell where zig is available.
- When you exit the shell, Zig is no longer available.

{% highlight bash %}
# create a temporary shell with tools
$ nix-shell -p zig

# or just run the tools 
$ nix run nixpkgs#zig
{% endhighlight %}


## [Using home-manager ⮺ 🏠](https://nix-community.github.io/home-manager/preface.html)

<div class="encart green" markdown="1">
Nix Home Manager is a tool in the Nix ecosystem that lets you manage your user-specific environment declaratively using Nix—similar to how NixOS manages system configuration, but applied to a user’s home directory and personal setup. - [ChatGPT](https://chatgpt.com/share/6975e6a4-7990-800d-bdbd-6764ff1ae249)
</div>

Rather than managing package one by one like with `nix profile` it enable to specify a desired setup though
 [`~/.config/home-manager/home.nix`](https://nix-community.github.io/home-manager/usage.html). It can cover dot_file or on the contrary be used in conjunction with cheznoi - [chatgpt](https://chatgpt.com/share/6a621de9-4578-83eb-b921-90c26aadd4e4) / [2](https://chatgpt.com/share/6a5f857d-d758-83eb-8797-7ff1c61fc09a)

It will recreate the desired scope from

```bash
$ home-manager switch
```

### [Update  ⮺](https://chatgpt.com/share/6a9d7a8d-e390-83eb-801e-191cab288994)

To update nixpkg

```bash
$ cd ~/.config/home-manager
$ nix flake update nixpkgs
$ home-manager switch --flake .

```

### [Setup ⮺]({% post_url 2026-01-27-linux-system-guideline %})

- use [chez moi]({% post_url 2026-02-01-config-chezmoi %}) for archiving sharing and dotfile
- use home manager for user package deployment and setup

**Notes** home manager and nix profile can be used together and it shouldn't be a problem as lons as they [don't overlapp](https://chatgpt.com/share/6a6220e8-8e44-83eb-8270-ec25ddf5c11a)


### [ Install ⮺ 📥](https://chatgpt.com/share/6a6deaaa-7dac-83eb-962a-b84c80afe9ca)

On Linux Mint, you use Home Manager in standalone mode (not as a NixOS module).
- [Install Nix](#install-)
- [Enable flakes]({% post_url 2021-02-05-build-system-nix %}#using-flakes-)
- Initialize Home Manager

```bash
$ nix run home-manager/release-26.05 -- init --switch
# This create (versioned by chezmoi)
~/.config/home-manager/
├── flake.nix
└── home.nix
```

- Edit your configuration, [see below]()
- Apply changes: `$ home-manager switch`


### User packages

ex of user packages setup

```bash
$ micro ~/.config/home-manager/home.nix
{
  home.packages = with pkgs; [
    git
    fd
    ripgrep
    fzf
    tmux
    neovim
  ];

  home.stateVersion = "25.05";
}
```

### Misc Config
- [programs.home-manager.enable = true](https://chatgpt.com/share/6a6df389-e320-83eb-a35a-dc621d151671) - self install / update


## [Using Flakes ⮺ ❄️](https://chatgpt.com/share/6974dc8b-4770-800d-b838-05e4323d7085) 

Flakes are now the standard way to use Nix.

see [Nix Flakes]({% post_url 2021-02-05-build-system-nix %})

## ~~Using nix-env~~ (deprecated)

**permanent installation for your use**

This installs Zig in your user profile  
This will stick with your user account.

```bash
$ nix-env -iA nixpkgs.zig
```

# [Nix and sudo? ⮺ 🛃](https://chatgpt.com/share/697f8013-6144-800d-8562-e2804fcc47d5)

<div class="encart red" markdown="1">
Nix packages don’t mix with sudo the way system package managers do, and that’s usually by design.
</div>

Nix installs packages into user profiles (~/.nix-profile).
sudo resets PATH for security, so it doesn’t see user-installed Nix binaries.


