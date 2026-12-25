Changelog and customization tips for my Arch Linux system, which is running on a Dell Precision 5530 laptop (same machine as the [XPS 15 (9570)](https://wiki.archlinux.org/index.php/Dell_XPS_15_9570).) If nothing else, it's a record of things I tend to forget.

![](desktop_dirty.png)
*Obligatory "dirty" screenshot running an even more obligatory MNIST example. Also, I like GNOME. (So sue me.)*

<!-- To update TOC: Ctrl+Shift+P -> Markown All In One: Update Table of Contents -->
- [Installation](#installation)
  - [UEFI prep](#uefi-prep)
  - [Tip: Use a distribution](#tip-use-a-distribution)
  - [Home folder on separate partition (after install)](#home-folder-on-separate-partition-after-install)
- [NVIDIA GPU (580xx legacy driver)](#nvidia-gpu-580xx-legacy-driver)
- [Backup](#backup)
- [Data science setup](#data-science-setup)
  - [R](#r)
  - [Python (conda)](#python-conda)
  - [Julia](#julia)
- [Miscellaneous](#miscellaneous)
  - [Package maintenance](#package-maintenance)
  - [HiDPI](#hidpi)
  - [MS Outlook (and other Office 365 apps)](#ms-outlook-and-other-office-365-apps)
  - [Tilix](#tilix)
  - [Printing](#printing)
  - [Shell/TTY](#shelltty)
  - [Manually compile a package from source with edited PKGBUILD (Julia example)](#manually-compile-a-package-from-source-with-edited-pkgbuild-julia-example)
  - [Touchpad](#touchpad)
  - [Removing Antergos](#removing-antergos)
- [Legacy](#legacy)
  - [NVIDIA GPU](#nvidia-gpu)
  - [JAX](#jax)
  - [GPU-enabled deep-learning (TensorFlow, CUDA, etc.)](#gpu-enabled-deep-learning-tensorflow-cuda-etc)

## Installation

### UEFI prep

Follow the [Arch wiki](https://wiki.archlinux.org/index.php/Dell_XPS_15_9560#UEFI). Basically (1) switch SATA mode from RAID to ACHI, (2) disable secure boot, and (3) change fastboot to "Through" in "Post behaviour". Not sure that this last step is needed. I also enabled legacy BIOS drivers, since my system was having trouble reading the live USB.

### Tip: Use a distribution

You can, of course, build Arch from scratch. But not everyone ~~is a masochist~~ has time for that. I installed my Arch system using the ([sadly discontinued](https://github.com/grantmcdermott/arch-tips#removing-antergos)) Antergos project. Luckily, there are many more options available. I recommend either:

- [EndeavourOS](https://endeavouros.com/): Picking up where the super Antergos community left off. Comes with all of the benefits of a bleeding-edge Arch setup without the pain. This would be my first choice if I were starting anew.
- [Manjaro](https://manjaro.org/): Another good option that a lot of people swear by. (Note, this is actually a derivative of Arch with its own repositories, etc.)
- [Garuda](https://garudalinux.org/): This is an opinionated Arch derivative, with an emphasis on workstation performance, for example by using the Zen kernel. Lots of defaults are set up for the user, including btrfs and snapper for automatic snapshot backups.

### Home folder on separate partition (after install)

I think this was an option on the original install media, but I somehow missed it. At any rate, creating this after the fact wasn't too hard. I first created a GParted Live USB (download the ISO image [here](https://gparted.org/liveusb.php) and flash with Etcher). This was a lot quicker than creating a live USB of an entire distro and I only needed to resize some partitions anyway. From here, there are various guides (e.g. [here](https://help.ubuntu.com/community/Partitioning/Home/Moving) and [here](https://www.maketecheasier.com/move-home-folder-ubuntu/)) and I just followed along. FWIW, keeping your home directory on a separate partition is probably safer and also makes [distro hopping](https://www.maketecheasier.com/switch-between-linux-distros-without-losing-data/) easier.

## NVIDIA GPU (580xx legacy driver)

In January 2026 Arch replaced the `nvidia` (580) driver with `nvidia-open`, which only supports Turing (2018) and newer GPUs. My Quadro P2000 is Pascal, so it silently stopped working. The fix is NVIDIA's legacy 580 branch from the AUR (DKMS rebuilds it for each new kernel, hence the headers):

```sh
$ yay -S linux-headers nvidia-580xx-dkms nvidia-580xx-utils  ## replaces nvidia-open and nvidia-utils
```

The GPU stays powered off at boot to save battery. The same scripts as before (see [Legacy](#nvidia-gpu)) switch it on and off:

```sh
$ sudo bash ~/enablegpu.sh && sudo modprobe nvidia && nvidia-smi
$ sudo bash ~/disablegpu.sh  ## when done
```

The 580 driver supports up to CUDA 13.0, but CUDA 13 itself dropped Pascal, so stick to CUDA 12.x toolchains. For R torch, PyTorch 2.8's CUDA 12.8 builds also dropped Pascal, so use CUDA 12.6 via mlverse's `cuda12.6` runtime package (no system CUDA install needed):

```r
options(timeout = 3600)  ## libtorch is ~3 GB; R's default 60s timeout is too short
install.packages("cuda12.6", repos = c("https://mlverse.r-universe.dev", "https://cloud.r-project.org"))
install.packages("torch")
## Restart R, then library(torch) downloads the cu126 libtorch
torch::cuda_is_available()
```

([anvl](https://github.com/r-xla/anvl), a JAX-like XLA package for R, needs a CUDA 13.3 driver, so it's CPU-only on this card.)

## Backup

Very easy with rsync. See [this video](https://www.youtube.com/watch?v=oS5uH0mzMTg).

Given my external hard drive &mdash; which I named "PrecisionBackup", but for some reason is called "PrecisionBackup1" under the /media/ mount point &mdash; first do a dry run with:

```sh
$ bash ## zsh doesn't work for some reason
$ sudo rsync -aAXv --delete --dry-run --exclude=/dev/* --exclude=/proc/* --exclude=/sys/* --exclude=/tmp/* --exclude=/run/* --exclude=/mnt/* --exclude=/media/* --exclude="swapfile" --exclude="lost+found" --exclude=".cache" --exclude=".VirtualBoxVMs" --exclude=".ecryptfs" / /run/media/grant/PrecisionBackup
```
Exclude the `--dry-run` flag when you're read to go for real. (Update: I probably could/should have exclude the `/var/lib/docker/*` directory too to save space.)

## Data science setup

I followed (most of) the tips on Patrick Schratz' [outstanding guide](https://pat-s.me/arch-install-guide-for-r/). His setup is tailored to R and spatial analysis, which covers my major needs. Here is a list of things that I did in addition to that, including other languages and GPU setup.

### R

Again, see Patrick's [guide](https://pat-s.me/arch-install-guide-for-r/) for general installation and optimization tips. However, I also made the following additional changes.

#### Set a fixed *R* library path

I keep my packages in a fixed library under my home directory, and leave `/usr/lib/R` to pacman. A fixed path means that I don't start with an empty library after each minor R upgrade, which is what happens with the default versioned path (e.g. `~/R/x86_64-pc-linux-gnu-library/4.6`). Some compiled packages may still need reinstalling after an upgrade like that.

```sh
$ mkdir -p ~/R/library
$ echo 'R_LIBS_USER=~/R/library' >> ~/.Renviron
```

**Update:** I previously recommended making `/usr/lib/R` writable and installing everything there. Don't do this. R can then update the recommended packages (**lattice**, **MASS**, etc.) that ship with Arch's `r` package. If a newer version adds a file that `r` later ships too, then `pacman -Syu` fails with a "conflicting files" error.

If you have the old setup, you can migrate as follows. First, close any R sessions. If pacman is already blocked, let it overwrite the affected packages (those named in the error message), e.g.

```sh
$ sudo pacman -Syu --overwrite '/usr/lib/R/library/lattice/*,/usr/lib/R/library/spatial/*'
```

Next, create the new library using the commands above and clear any stale install locks. Then move everything that the `r` package doesn't own, and hand `/usr/lib/R` back to root. The last step is needed, since otherwise `update.packages()` can keep updating the recommended packages in place.

```sh
$ sudo rm -rf /usr/lib/R/library/00LOCK-*
$ comm -23 <(ls /usr/lib/R/library | sort) \
    <(pacman -Qlq r | sed -n 's|^/usr/lib/R/library/\([^/]*\)/$|\1|p' | sort) |
    xargs -I{} mv /usr/lib/R/library/{} ~/R/library/
$ sudo chown -R root:root /usr/lib/R
$ sudo chmod -R g-w /usr/lib/R
```

Most packages keep working after the move. The exceptions are compiled packages that stored the old path. This will find them, and you can then reinstall whatever it prints.

```sh
$ for so in ~/R/library/*/libs/*.so; do
    readelf -d "$so" | grep -E 'RPATH|RUNPATH|NEEDED' | grep -q 'R/library' && echo "$so"
  done
```

#### Install binary packages from Posit Package Manager

[Posit Package Manager](https://packagemanager.posit.co/) provides portable "manylinux" binaries that work on Arch (they require glibc 2.28 or newer), which saves compiling nearly everything from source. Add the following to your `~/.Rprofile`. Note that you need to [set the user agent](https://docs.posit.co/rspm/admin/serving-binaries.html#binary-user-agents), or else you'll silently get source packages.

```r
options(
  HTTPUserAgent = sprintf(
    "R/%s R (%s)",
    getRversion(),
    paste(getRversion(), R.version["platform"], R.version["arch"], R.version["os"])
  ),
  repos = c(CRAN = "https://p3m.dev/cran/__linux__/manylinux_2_28/latest")
)
```

Two things to be aware of:

- These binaries bundle their own system libraries, which don't get updated by pacman. You need to reinstall the R package to pick up any security fixes in those libraries.
- The occasional binary doesn't work on Arch. For example, **rsparse** failed to load for me with an `ELF load command address/offset not page-aligned` error. The solution is to install that package from source:

```r
install.packages("rsparse", repos = "https://cloud.r-project.org", type = "source")
```

#### Cache compiled code with ccache

Even with binaries, some packages still need to be compiled locally. I use [ccache](http://dirk.eddelbuettel.com/blog/2017/11/27/#011_faster_package_installation_one) for these, although it matters much less now that I'm mostly installing binaries. Since most of my cache had gone unused, I removed the old entries and lowered the size limit.

```sh
$ ccache --evict-older-than 365d
$ ccache -M 1G
```

#### Reinstall R packages after OpenBLAS update

**Update:** This should mostly affect locally compiled packages now, since Posit's manylinux binaries bundle their own system libraries.

An optimised BLAS library like OpenBLAS or MKL yields significant speed improvements. One [downside](https://twitter.com/grant_mcdermott/status/1199830893981884416) is that upgrading OpenBLAS requires manual reinstallation of the linked R packages. Trying to load the **sf** or **lfe** packages for example, will prompt the following error message: `libopenblas.so.3: cannot open shared object file: No such file of directory`

(Reason: R itself loads the packages and so they are "hidden" from the OS. This means that the normal OS resolution of dynamic library loading after an update &mdash; via `$ ldconfig` and co. &mdash; doesn't work.)

It's possible to fix this problem through trial and error; i.e. simply reinstall any package that prompts the above loading error manually. However, a much better way is to do everything in one fell swoop with [this script](https://gist.github.com/mllg/b9c75ded211df7df58942c5d647b9c43) from [Michael Lang](https://twitter.com/michellangts/status/1199990600919064576).

#### radian (advanced R console)

Patrick mentions in [radian](https://github.com/randy3k/radian) &mdash; a modern R console with a bunch of nice features &dash; in his guide. This entry is just to note that I needed to update my PATH, so as to include the location where the radian source script was installed. (I was duly notified about this during the pip installation).

```sh
$ echo 'export PATH="$HOME/.local/bin:$PATH"' >> .zshrc
$ source ~/.zshrc
```

### Python (conda)

Following [Jake Vanderplas](https://jakevdp.github.io/PythonDataScienceHandbook/00.00-preface.html#Installation-Considerations), I opted for Miniconda instead of the full-blown Anaconda install.

#### Add conda to path

In most cases, your conda environment should automatically get added to your PATH. However I installed Miniconda3 using bash before switching over to the zsh shell. As a result, I had to add the Miniconda directory to the zsh PATH environment variable (see [here](https://stackoverflow.com/a/35246794)).

```sh
$ echo 'export PATH="$HOME/miniconda3/bin:$PATH"' >> ~/.zshrc
$ source ~/.zshrc ## Or you can just close and reopen the shell
```

#### conda environments

To activate conda environments, you first need to initialise this capability for your particular shell (zsh, fish, etc.). However, this has the undesirable effect of automatically activating the previous conda env whenever you open the shell, regardless of whether you want to use conda or not. Luckily there's a pretty simple [solution](https://stackoverflow.com/a/54560785/4115816):

```sh
$ conda init zsh ## Initialise. Then log out and then back in.
$ conda config --set auto_activate_base false ## Stop automatic activation.
```

Once that's done, it's easy to activate and switch between environments

```sh
$ conda info --envs ## list all environments
$ conda activate tf_gpu ## activate the "tf_gpu" environment
$ conda deactivate
```

#### Add channels

Necessary, for example, when I wanted to add the Apache Arrow C++ module from Conda Forge.

```sh
$ conda config --add channels conda-forge
$ conda config --set channel_priority strict
```

### Julia

There's a distributed version of Julia via the Arch community repos, but I eventually switched to using the official Julia binaries instead as is [recommended](https://julialang.org/downloads/platform.html). To take the pain out managing subsquent versions and updates, I used the handy [JILL](https://github.com/abelsiqueira/jill) script:

```sh
$ sudo bash -ci "$(curl -fsSL https://raw.githubusercontent.com/abelsiqueira/jill/master/jill.sh)"
```
#### Fix `GLIBCXX_3.4.26 not found` error (RCall)

This is a known issue. See: https://discourse.julialang.org/t/glibcxx-3-4-26-not-found-in-rcall/29113/11

First ID which version of JUlia is being used/symlinked.

```sh
readlink -f /usr/local/bin/julia
```

For example, gives me `/opt/julias/julia-1.5-latest/bin/julia`. So the file I need to replace is `/opt/julias/julia-1.5-latest/lib/julia/libstdc++.so.6
`. I created a backup first just in case.

```
JULIA_HOME="/opt/julias/julia-1.5-latest"
sudo mv $JULIA_HOME/lib/julia/libstdc++.so.6 $JULIA_HOME/lib/julia/libstdc++.so.6_backup
sudo cp /usr/lib/libstdc++.so.6 $JULIA_HOME/lib/julia/
```

## Miscellaneous

### Package maintenance

Lessons from letting ~600 updates pile up.

**Update about weekly** (`yay -Syu`), so batches stay small and breakage is easy to trace. Never install a single package on top of a stale system (`pacman -Sy foo`): Arch doesn't support partial upgrades, and pacman will refuse with errors like `installing poppler (x) breaks dependency 'poppler=y'`. Upgrade everything first. For the same reason, don't pin the kernel or NVIDIA driver with `IgnorePkg`; the kernel, its modules and the driver must match. (The 580xx DKMS driver rebuilds itself on each kernel upgrade; if that build fails, the laptop still boots on the Intel GPU.)

**Faster downloads.** Pacman 7 defaults to `ParallelDownloads = 5` (and `DownloadUser = alpm`), but only if you merge its new `/etc/pacman.conf.pacnew`. Check for unmerged config updates now and then:
```sh
$ find /etc -name '*.pacnew'
```
Refresh the mirrorlist with recently synced, nearby HTTPS mirrors (plain `--latest 20` picks mirrors worldwide, which time out):
```sh
$ sudo reflector --country US --protocol https --age 12 --latest 20 --sort rate --save /etc/pacman.d/mirrorlist
```

**Clean out cruft.** Orphans (packages installed as dependencies that nothing needs anymore) and foreign (AUR or dropped-from-repo) packages:
```sh
$ pacman -Qdtq  ## orphans
$ pacman -Qm    ## foreign packages; stale ones may be gone from the AUR or long out of date
```
Always dry-run a removal first, because `-Rns` also removes dependencies (e.g. removing `byobu` took `tmux` with it):
```sh
$ pacman -Rsp --print-format '%n' foo bar   ## list what would go
$ sudo pacman -D --asexplicit tmux           ## protect anything you want to keep
$ sudo pacman -Rns foo bar
```

### HiDPI

**Update** I've written a [shell script](https://gist.github.com/grantmcdermott/fa3c90179f7b5613dcf267745bf07081) that automates a lot of the steps outlined below. Just run `$ sudo bash hidpi.sh`. Particularly useful after sytem/application updates, since it saves have to do everything manually.

The [Arch wiki](https://wiki.archlinux.org/index.php/HiDPI) has the goods here. I've even added a few sections for things that I had to troubleshoot. (E.g. Gnome Shell text scaling for Xorg sessions, although I primarily use Wayland.) Here are some additional things beyond that:

#### Remove old GDK scaling variables (Wayland)

My `/etc/environment` had `GDK_SCALE=2` and `GDK_DPI_SCALE=0.5` left over from the original install. That pair is an Xorg workaround (double everything, then halve the text back). On Wayland, GNOME already does the 2x scaling, so the `0.5` just halves text in GTK3 apps, e.g. Firefox and Tor Browser look tiny. (GTK4 apps ignore it, which is why it's easy to miss.) Delete both lines and log out/in:
```sh
$ sudo sed -i.bak -e '/^GDK_DPI_SCALE=/d' -e '/^GDK_SCALE=/d' /etc/environment
```
To test first, launch an app with them unset, e.g. `env -u GDK_DPI_SCALE -u GDK_SCALE torbrowser-launcher`.

#### RStudio

Annoyingly, I added a wiki section on RStudio HiDPI scaling that was removed by a mod for reasons that make [absolutely no sense](https://wiki.archlinux.org/index.php?title=HiDPI&diff=586566&oldid=586565). At any rate if your RStudio fonts are too big, try editing the RStudio desktop app so that it recognizes an appropriate QT_SCALE_FACTOR environment variable. (A scaling of 0.5 works well for me, but play around.) Open `/usr/share/applications/rstudio.desktop` with your preferred text editor as root. Then change the first line to:

```
Exec=env QT_SCALE_FACTOR=0.5 /usr/bin/rstudio-bin %F
```

Next time you launch RStudio, all of the fonts (including menu items) should now be correctly scaled.

### Required packages

Rstudio has started to require OpenSSL 1.1 (the package is called openssl-1.1). It's not enough to have the latest version of OpenSSL installed. The error you'll see is the following when trying to launch Rstudio from the terminal (GUI will just fail):

```
rstudio: error while loading shared libraries: libcrypto.so.1.1: cannot open shared object file: No such file or directory
```



#### Texstudio

This one took a little bit of troubleshooting. Everything was way too big initially. To fix, first go to _Options > Configure TeXstudio > Adv. Editor > Hacks/Workarounds_. (Note: Make sure the "Show Advanced Options" box at the bottom of the configure panel is checked.) Uncheck _Try to automatically choose best display options_. Then, change _Render Mode_ to "Qt". Cick OK and close TeXstudio.

Once that's done, similarly to what we did for RStudio, open up the desktop app at `/usr/share/applications/texstudio.desktop` and add an appropriate scaling factor.

```
Exec=env QT_SCALE_FACTOR=0.5 texstudio %F
```

Re-open Texstudio and bath in the serenity of your correctly scaled workspace.

#### Linux console font

Another thing I'll add explicitly here is how to change the default Linux Console font that appears when booting up (or when booting into TTY). First download the terminus fonts family:
```sh
$ pac install terminus-font
```
You can then see the set of available fonts by typing `ls /usr/share/kbd/console`. To temporarily test out a larger font, type
```sh
$ setfont ter-132n
```
(Type `showconsolefont` if you want to see a table of the font's glyphs and letters).

To set this font permanently, open `/etc/vconsole.conf` with nano and add
```
FONT=ter-132n
```

#### GNOME Shell theme font size

I scale up the shell text (top bar, menus, lock screen) via my shell theme ([Nordic](https://github.com/EliverLara/Nordic), installed from the AUR as `nordic-theme-git`, since the tagged `nordic-theme` release is from 2022). Rather than editing the packaged CSS, which every update overwrites, I use a small override theme at `~/.themes/Nordic-HiDPI/gnome-shell/gnome-shell.css`:
```css
@import url("/usr/share/themes/Nordic/gnome-shell/gnome-shell.css");

stage { font-size: 20pt; }
```
Then select it with `$ dconf write /org/gnome/shell/extensions/user-theme/name "'Nordic-HiDPI'"`. (The User Themes extension applies the change immediately.)

Two gotchas:

1. **Shell text suddenly small after a GNOME upgrade.** Check `$ gnome-extensions info user-theme@gnome-shell-extensions.gcampax.github.com`. If it says `OUT OF DATE`, there's probably a stale copy in `~/.local/share/gnome-shell/extensions/` shadowing the system one in `/usr/share/gnome-shell/extensions/`. Remove the local copy and log out/in.

2. **Lock screen text small after suspend.** GNOME disables every extension whose `metadata.json` doesn't list `unlock-dialog` in `session-modes`, so User Themes switches back to the default theme while the screen is locked. I patch the system copy of the extension with a pacman hook so it survives updates. The script, `/usr/local/bin/user-theme-lockscreen` (`chmod +x`):
   ```sh
   #!/bin/sh
   f=${1:-/usr/share/gnome-shell/extensions/user-theme@gnome-shell-extensions.gcampax.github.com/metadata.json}
   grep -q '"session-modes"' "$f" ||
       sed -i 's/^  "uuid":/  "session-modes": ["user", "unlock-dialog"],\n  "uuid":/' "$f"
   ```
   and the hook, `/etc/pacman.d/hooks/user-theme-lockscreen.hook`:
   ```
   [Trigger]
   Operation = Install
   Operation = Upgrade
   Type = Package
   Target = gnome-shell-extensions

   [Action]
   Description = Enabling User Themes on the lock screen...
   When = PostTransaction
   Exec = /usr/local/bin/user-theme-lockscreen
   ```
   Run the script once with sudo, then log out/in.

### MS Outlook (and other Office 365 apps)

My university mail system runs on MS Outlook (Exchange). While it's certainly possible to connect to the Exchange system using standard Linux mail apps like Evolution, Thunderbird, etc., I enountered slight (and slightly annoying) delays across my devices. Luckily, it's now possible to run Outlook &mdash; or, indeed, any other web app &mdash; "natively" on Linux thanks to [**nativefier**](https://github.com/jiahaog/nativefier). On Arch, there's even an [AUR package](https://aur.archlinux.org/packages/ms-office-online-nativefier/) that installs the whole Office 365 suite for you. However, I opted to install and configure a nativefied Outlook app myself, so that I could run it as a separate entity. (It's not *really* separate as you can still switch between the different Office 365 apps, but you get the point.) Start by installing the Node.js nativefier command line tool.

```sh
$ npm install nativefier -g
## Or, use the packaged AUR version: https://aur.archlinux.org/packages/nodejs-nativefier/
# $ pac install nodejs-nativefier
```

Next, create the app

```sh
$ nativefier -n "Outlook-Office365" --maximize --show-menu-bar --internal-urls ".*(office|office365|sharepoint|microsoft|onenote|microsoftazuread-sso|microsoftonline)\.(com).*" --tray --counter --single-instance 'https://outlook.office.com/owa'
```

This will create a folder called `outlook-office-365-linux-x64` in your current directory containing all of the scaffolding needed to run the Outlook app. So you can start Outlook from the shell simply by calling 

```sh
$ ./outlook-office-365
```

At this point, everything is good to go. (Simple!) However, I wanted to make some additional configurations, so that Outlook could be run as a regular desktop app in Gnome (i.e. click to open) and also fix some HiDPI scaling issues. There are some good resources for how to do this (e.g. [this](https://www.leowkahman.com/2018/03/22/running-whatsapp-allo-todoist-onenote-on-ubuntu/) one for Ubuntu), but here's a quick rundown of my own steps. The first step is optional, but moving the folder to `/opt` allows other users to access the new Outlook app too.

```sh
$ sudo mv outlook-office-365-linux-x64 /opt ## Optional: Move the app folder to /opt
```

Next, you want to find the hexidemical (6-character) "suffix" associated with your particular app instance. This hexidecimal string represents the so-called `WMClass` property of your app, preserving your session state so that you don't need to keeping logging in every time. From a practical perspective, finding the `WMClass` string will prevent additional Outlook icons from popping up in your desktop launcher whenever you start the app. (More [here](https://github.com/jiahaog/nativefier/issues/204#issuecomment-287615617) and [here](https://askubuntu.com/a/367851).) There are a couple of ways to find the `WMClass`, but the simplest is probably just to start the app if you haven't already (`$ /opt/outlook-office-365-linux-x64/outlook-office-365`). Then, run the following command in your terminal and click on your Outlook app window.

```sh
## Run this command and then click on your open Outlook app window
$ xprop WM_CLASS
## Should return shomething like: 
## WM_CLASS(STRING) = "outlook-office-365-nativefier-xxxxxx", "outlook-office-365-nativefier-xxxxxx"
```
Now that you have the `WM_CLASS`, we can create our desktop app entry. Create a new `ms-outlook.desktop` file by running

```sh
$ sudo nano /usr/share/applications/ms-outlook.desktop
```
and then pasting across the below text chunk. Don't forget to replace `xxxxxx` in the bottom line with your actual `WM_CLASS` string. (Also: Drop the `--force-device-scale-factor=2` flag if you aren't on a HiDPI machine.)

```sh
[Desktop Entry]
Name=MS Outlook
Comment=MS Outlook (nativefier)
GenericName=Outlook
Exec=/opt/outlook-office-365-linux-x64/outlook-office-365 --force-device-scale-factor=2
Terminal=false
Type=Application
Icon=/opt/outlook-office-365-linux-x64/resources/app/icon.png
StartupNotify=true
StartupWMClass=outlook-office-365-nativefier-xxxxxx
```
Save and close (`Ctrl+X`, `y`). Finally, update your icon cache.

```sh
## Change to your default theme locationas needed
$ sudo gtk-update-icon-cache /usr/share/icons/hicolor -f
```

You should now able to launch Outlook like any desktop app (e.g. using the super key in Gnome and search for "outlook"). It can also be added to your launcher favourites in the usual way. (See my desktop screenshot at the top of this README.)

### Tilix

I prefer [Tilix](https://gnunn1.github.io/tilix-web/) to the default Gnome terminal. The old way of changing the default terminal no longer works in the latest versions of Gnome (see [here](https://bbs.archlinux.org/viewtopic.php?id=246952)). But a simple solution that covers most use cases is to modify the "Ctrl+Alt+T" shortcut. Go to `Settings > Devices > Keyboard Shortcuts`. At the bottom, change the "Terminal" command entry to "tilix" (from ").

### Printing

My home printer had been found automatically at first. However, I couldn't find it after a while for some reason. Adding it manually was a pain, because I didn't have the correct permissions in CUPS. (Adding myself to the "cups" user group didn't work either.) I solved the problem by following [these instructions](https://kernelmastery.com/enable-regular-users-to-add-printers-to-cups/).

### Shell/TTY

#### Wi-fi from Shell/TTY

Relevant to cases where you need to log into the Shell/TTY to fix some hanging/freeze problem (e.g. CUDA/NVIDIA above). The easiest way I've found is to use `nmcli` (command line version of network manger). To see the available SSIDs type
```sh
$ nmcli dev wifi
```
Then connect with
```sh
$ nmcli dev wifi connect SSID_NAME password SSID_PASSWORD
```

#### Starting Gnome session from Shell/TTY

Similar rationale to the above:
```sh
$ XDG_SESSION_TYPE=wayland dbus-run-session gnome-session
```

Alternatively, launch via GDM:
```sh
$ sudo systemctl start gdm
```

### Manually compile a package from source with edited PKGBUILD (Julia example)

I initally installed [Julia](https://julialang.org/) via the Arch community repos. However, a build problem cropped up when upgrading to Julia 1.2.0; see [bug report](https://bugs.archlinux.org/task/63536?project=5&string=julia) and [GitHub issue](https://github.com/JuliaLang/julia/issues/33038). I ultimately took this as a sign to install the official Julia binaries instead. (See [above](#julia).) However, this also seemed like a good chance to practice compiling a package from the community repos with an edited PKGBUILD. There's suprisingly little guidance about this online, although [this Manjaro forum thread](https://forum.manjaro.org/t/how-to-install-pkgbuild-file-downloaded-manually/69365/2) proved very helpful. My full steps as follows:

1. Create some folder to download the relevant files to.  I used `~/julia` but I don't think the location really matters.
```sh
$ mkdir ~/julia
$ cd ~/julia
```
2. Download/create the [PKBUILD and ancilliary files](https://git.archlinux.org/svntogit/community.git/tree/trunk?h=packages/julia) to this location. There may be a smart way to to this automatically, but I just created the files manually using nano+copy+paste.
3. Edit the PKGBUILD (and any other files) as needed.
4. Build the package. This will take a while. Note: Using regular `$ makepkg -si` gave me errors. So instead I used:
```sh
$ makepkg -g >> PKGBUILD
#$ makepkg ## Gives GPG verification error. Fix that below first:
$ gpg --recv-key 66E3C7DC03D6E495 ## Add GPG key
$ makepkg ## NB: Don't use sudo!
```
5. Install the **pkg.tar** file. Be careful not to confuse with any of the other .tar files lying around in the same directory.
```sh
$ sudo pacman -U julia-2:1.2.0-1-x86_64.pkg.tar
```
6. The updated version of Julia was now ready to go:
```sh
$ julia
```

### Touchpad

_Note: Only relevant for the Plasma DE, which I'm no longer using._ The KDE graphical touchpad settings (*System Settings > Input Devices > Touchpad*) didn't seem to last and kept reverting back to the default behaviour. So I [installed](https://wiki.archlinux.org/index.php/Libinput#Installation) `libinput` and then followed the final section of [this guide](https://www.dell.com/support/article/us/en/04/sln308258/precision-xps-ubuntu-general-touchpad-mouse-issue-fix?lang=en) (See Fig. 7) to get tapping, right-click two finger tap, etc. working.

### Removing Antergos

Following the [resolution of the Antergos Project](https://antergos.com/blog/antergos-linux-project-ends/), I removed all (or, at least, most) of the residual Antergos libraries following [these](https://forum.antergos.com/topic/11878/antefree-gnome) [guides](https://forum.antergos.com/topic/11887/antefree-gnome-cleaning-from-aur). This leaves a pure Arch system.

In related news, [Endeavour OS](https://endeavouros.com/) has picked up where Antergos left off and looks really cool.

## Legacy

Sections that no longer apply to my current setup, kept for the record. The NVIDIA GPU section below describes the original (pre-2026) driver setup; for the current one, see [NVIDIA GPU (580xx legacy driver)](#nvidia-gpu-580xx-legacy-driver). The JAX and TensorFlow notes date from 2020 and assume a system CUDA install (`cuda` package), which I no longer have.

### NVIDIA GPU

My Dell Precision 5530 laptop comes with a hybrid graphics system comprised of two card: 1) an integrated Intel GPU (UHD 630) and 2) an NVIDIA Quadro P2000. After various steps and misteps trying to install the NVIDIA drivers, I finally got everything working thanks to [this outstanding guide](https://wiki.archlinux.org/index.php/Dell_XPS_15_9570#Manually_loading/unloading_NVIDIA_module) on the Arch wiki. (Which, in turn, is based on this [this community thread](https://bbs.archlinux.org/viewtopic.php?pid=1826641#p1826641).). Some high level remarks:

- ~~The NVIDIA GPU and drivers only appear to work well on the Xorg session. Wayland performance is still shaky, or not even supported AFAIK.~~ Scratch that. The GPU is working just fine on the Wayland session. (Admittedly, I'm using it primarily for computation, not gaming.)
- The way the setup works is that the discrete NVIDIA GPU is switched off by default when the computer boots up to save battery life, etc.
- To turn it on, I just need to run a simple shell script that I've saved to my home directory.

```sh
$ cd ~ ## Just emphasising the location
$ sudo bash enablegpu.sh ## 'sudo bash disablegpu.sh' to turn off. Or, just shut down.
$ nvidia-smi ## Optional: confirm that the NVIDIA card has been enabled
```

**Tip:** To monitor GPU use and performance (a la `htop`), run `$ watch -n 1 nvidia-smi`. Or, you can install the [gpustat](https://github.com/wookayin/gpustat) command line utility and ran `$ gpustat -i`.

With the NVIDIA chip working, it's now fairly straightforward to set up a GPU-enabled deep-learning environment (see [here](https://github.com/grantmcdermott/arch-tips#gpu-enabled-deep-learning-tensorflow-cuda-etc)).

PS &mdash; As noted above, my working NVIDIA setup only came after various misteps. And the "solution" to these misteps back then was basically just to keep the discrete GPU switched off at all times. Thankfully, the real solution was easy enough thanks to the Arch wiki guide. Still, for posterity and since I learned a lot from working through these steps, the old changelog is under the fold...

<details>
  <summary>Old NVIDIA changelog (click to expand) </summary>
   I initially tried to get CUDA support going by installing the `nvida` package from the Arch repositories... Which turned out to be a mistake! The system would boot up fine, but I was subsequently presented with a blank screen once I got passed the GRUB menu.

   **Solution:** Boot directly into the shell (i.e. TTY) and uninstall the nvidia package: Press "Ctr-Alt-F2" at the grub menu and then hit "e" to edit the selection. Look for the line starting with "linux" and add "3" (without the quotation marks) to the end of that line. F10 to exit and then you will be presented with the shell upon booting up. Enter your username, followed by your password. Finally, uninstall the nvidia package by typing `sudo pacman -Rs nvidia` and
   reboot as normal ("CTR-ALT-DEL").

   **Update:** After some package and system updates, I'm back to the post-login blank screen! Weirdly, starting GDM from TTY1 (see above) works fine, so this is my current workaround. Have left a question on the [Antergos forum](https://forum.antergos.com/topic/11077/blank-screen-after-log-in-nvidia-issue) about this.

   **Update 2:** Added "nouveau.modeset=0" to the [kernel boot parameters](https://wiki.archlinux.org/index.php/Kernel_parameters#GRUB) as per various online suggestions:
   ```sh
   $ sudo nano /etc/default/grub
   ```
   Add "nouveau.modeset=0" to the GRUB\_CMDLINE\_LINUX\_DEFAULT variable. Then CTL+X and "y" to save. Re-generate the grub.cfg file:
   ```sh
   $ sudo grub-mkconfig -o /boot/grub/grub.cfg
   ```

   This solves the log-in and hibernate problem... but only for Xorg. In other words, now my Wayland session(s) have disappeared!

   **Update 3:** Have tried various fixes in the interim, including removing KDE/Plasma entirely in case there were some sytem conflicts with Gnome. I also tried removing the folder `~/.config/gnome-session` as per [this thread](https://bbs.archlinux.org/viewtopic.php?pid=1708172#p1708172). Didn't work. In fact, it turns out that the issue of GDM not being able to recognize Wayland sessions is common. Here are some relevant threads: [1](https://bbs.archlinux.org/viewtopic.php?id=225477), [2](https://www.reddit.com/r/archlinux/comments/823ye9/wayland_with_gnome/), [3](https://www.reddit.com/r/archlinux/comments/89vkwq/gnomegdm_issue_no_wayland_session/), [4](https://www.reddit.com/r/archlinux/comments/9wycf1/wayland_option_gone_from_login_screen_gnomegdm/). Will read through these various threads and try different options.

   **Update 4:** Solved! Thanks to [this](https://www.reddit.com/r/archlinux/comments/9wycf1/wayland_option_gone_from_login_screen_gnomegdm/) suggestion, I needed to enable early KMS start. (Basically, my laptop is too fast for its own good.) The full solution then is to disable modesetting for the Nouveau driver (see **Update 2** above) and enable early KMS start for the integrated Intel GPU, by adding following Intel modules to `/etc/mkinitcpio.conf`:
   ```
   /etc/mkinitcpio.conf
   ---
   MODULES=(intel_agp i915)
   ```

   Once that's done, regenerate initramfs:
   ```sh
   $ sudo mkinitcpio -p linux
   ```

   Reboot and I can now log directly into Gnome Wayland from GDM.

</details>

### JAX

I already have a GPU-enable CUDA installation (see [below](#gpu-enabled-deep-learning-tensorflow-cuda-etc)), so opted for the [JAX](https://github.com/google/jax) version that comes with both CPU and GPU support. For some reason, JAX expects CUDA to be located at `/usr/local/cuda-X.X`, so I first had to symlink with my actual CUDA install location.

```sh
$ sudo ln -s /opt/cuda /usr/local/cuda-10.2
```

(The JAX installation guide also suggests the possibility of using an `XLA_FLAGS` environment variable to solve this problem, but that didn't work for me. More [here](https://github.com/google/jax/issues/989#issuecomment-654423424).)

After that, I just used the suggested shell command to auto-install the right JAX version for my system.

```sh
$ pip install --upgrade https://storage.googleapis.com/jax-releases/`nvidia-smi | sed -En "s/.* CUDA Version: ([0-9]*)\.([0-9]*).*/cuda\1\2/p"`/jaxlib-0.1.51-`python3 -V | sed -En "s/Python ([0-9]*)\.([0-9]*).*/cp\1\2/p"`-none-manylinux2010_x86_64.whl jax
```

### GPU-enabled deep-learning (TensorFlow, CUDA, etc.)

This section presumes that you have enabled your discrete GPU and installed the NVIDIA drivers ([here](https://github.com/grantmcdermott/arch-tips#nvidia-gpu)). After that, you have a couple of options. I actually ended up installing several CUDA-enabled environments, since I have the disk space and this was easy enough to do. As you as wish.

#### conda

As per [this](https://towardsdatascience.com/tensorflow-gpu-installation-made-easy-use-conda-instead-of-pip-52e5249374bc) killer blog post, all you need is

```sh
$ conda create --name tf_gpu tensorflow-gpu
```

#### Arch repos

Alternatively, you can also install the TensorFlow packages directly from the [official Arch repos](https://www.archlinux.org/packages/?sort=&q=tensorflow&maintainer=&flagged=). For the GPU-versions:

```sh
$ pac install tensorflow-cuda python-tensorflow-cuda
```

#### R

Finally, you can go through the excellent [tensorflow and keras](https://tensorflow.rstudio.com/) packages built for R. These allow for various installation options depending on your setup, as well as multiple installations for different Python virtual environments.

For example, the default `install_keras(tensorflow = "gpu")` approach will download and install everything to a new virtual environment located at `~/.virtualenvs/r-reticulate`.

As another example, assume that you already created the "tf_gpu" conda environment described above. Then you obviously don't need to install the whole Python setup again. Instead, just tell R to interface with this existing environment as follows:

```r
library(keras)
use_condaenv("tf_gpu") ## Now build your DL model...
```
