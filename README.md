# Lain-Wired-GRUB
A Serial Experiments Lain themed GRUB bootloader theme.

    <p align="center">
  <img src="preview.jpg" width="800">
</p>

## Features
- Custom "Wired" aesthetic with glitch effects.
- Optimized for 1920x1080 (tested on Arch Linux).
- Custom cyan rounded selection box.
- Terminus font integration.

## Installation
1. Git clone the repo  
    
    git clone https://github.com/Bigland-Bash-Dev/Lain-Wired-GRUB.git 


cd into the directory where you did your git clone and copy the folder contents to `/boot/grub/themes/`

    For Example: sudo cp ~/Lain-Wired-GRUB.git /boot/grub/themes/ 
    
2. Update `/etc/default/grub` to include:
   `GRUB_THEME="/boot/grub/themes/lain-wired/theme.txt"`

You can edit your grub file with your favorite editor! vim , nano , emacs ;)

    sudo vim /etc/default/grub 

3. Run `sudo grub-mkconfig -o /boot/grub/grub.cfg`

## Customization

You can change the name by editing the theme.txt inside of /boot/grub/themes/theme.txt

    Look for the # --- PERSONAL GREETING --- block and modify  text = "HELLO, NATHAN" change it to whatever you want! make sure you include the double quotes!!!


Dont forget to run sudo grub-mkconfig -o /boot/grub/grub.cfg test the new theme by giving your system a reboot :)


## If you enjoy this theme please feel free to leave a star on github! :)


## Future plans!!

Adding some custom icons to the boot menu entries. arch, windows, gentoo, etc...
