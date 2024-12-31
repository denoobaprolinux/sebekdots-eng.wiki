# Instructions to install Sebekdots

since I haven't created a program/script to install the dotfiles, I've created this step-by-step tutorial, proven already in my Spanish repository, so you'll be able to install this dotfiles successfully.

## Steps:

1. Install cmake to be able to install Yay

`sudo pacman -S cmake`

2. Install Yay

### Alternative 1 (I used this one):

`sudo pacman -S --needed git base-devel `

`git clone https://aur.archlinux.org/yay.git `

`cd yay makepkg -si`

### Alternative 2:

`sudo pacman -S --needed git base-devel `

`git clone https://aur.archlinux.org/yay-bin.git `

`cd yay-bin `

`makepkg -si`

3. Install Chaotic-AUR (website https://aur.chaotic.cx/):

`sudo pacman-key --recv-key 3056513887B78AEB --keyserver keyserver.ubuntu.com `

`sudo pacman-key --lsign-key 3056513887B78AEB `

`sudo pacman -U 'https://cdn-mirror.chaotic.cx/chaotic-aur/chaotic-keyring.pkg.tar.zst'`

`sudo pacman -U 'https://cdn-mirror.chaotic.cx/chaotic-aur/chaotic-mirrorlist.pkg.tar.zst'`

4. Add the repository to /etc/pacman.conf:

**[chaotic-aur] **
**Include = /etc/pacman.d/chaotic-mirrorlist**

5. Clone Sebekdots:

`git clone https://github.com/andrewsebek/sebekdots-eng.git`

6. Install Dependencies:

**Using Pacman:**

sudo pacman -S nwg-clipman cliphist waybar nwg-look nwg-menu nwg-drawer rofi-wayland swww grim swappy slurp network-manager-applet pacman-contrib trizen blueman kooha udiskie python-pywal yad yay -S hyprlock swayosd-git swaync-git

**Building Eww:**

Enable plugins in Hyprland and activate hyprexpo:

sudo pacman -S cpio meson hyprpm update hyprpm add https://github.com/hyprwm/hyprland-plugins hyprpm enable hyprexpo

Create the folder /home/user/Imágenes/Wallpapers and within that folder create the "Set" folder, and place a wallpaper there

Unzip the files "neuropolitical.zip", "Monofur.zip", and "fast_hand.zip", then cut/copy their contents into the "fonts" folder (create it under /home/user/.local/share)

Go to a terminal and install the fonts with the following command:

fc-cache -f -v

Copy the folders hypr, kitty, nwg-panel, nwg-drawer, rofi, sncabajo, sncabajocentro, sncarriba, sncarribacentro, sncizq, wal, and waybar from /where/you/cloned/Sebekdots to /home/user/.config

Open a terminal and go to the folder /home/user/.config/waybar and give execution permissions to all scripts there with the following command:

chmod +x *.sh

Then go to the "themes" folder within the previous path and give execution permissions to themeswitcher.sh:

chmod +x *.sh

You should also give execution permissions to the scripts in the /home/user/.config/hypr folder:

chmod +x *.sh

Go back to the folder /home/user/.config/waybar and run the "wallpaper.sh" script by typing in a terminal:

./wallpaper.sh

Press the keybinding Super + Shift + Q to load the default Waybar (Classic - Bottom)

Use the Waybar Theme Switch button to select another theme and apply the changes to the system

Unzip the file "candy-icons.tar.xz" and after unzipping, copy its contents to the /home/user/.icons folder (create it if you don’t have it)

Open GTK Settings and select your icon pack

To make the on-screen indicators work, you must enable the service. To do so, run in a terminal:

sudo systemctl enable --now swayosd-libinput-backend.service

If you need to see the list of Sebekdots keyboard shortcuts, access the help screen by pressing Super + A (Very useful).

ENJOY YOUR DOTFILES!
