`sudo gedit /usr/share/plymouth/themes/bgrt/bgrt.plymouth`

![](https://github.com/RomanVoynich/notes/blob/main/disable-logo.webp)

## Set Ubuntu System Logo

`sudo cp ~/Downloads/splash-1920.png /usr/share/plymouth/themes/spinner/background-tile.png`

## Fedora
`$ plymouth-set-default-theme --list`
spinner
charge
details
text
tribar

`sudo plymouth-set-default-theme spinner -R`

# Для Fedora 
sudo dnf install plymouth-plugin-script

[тема](https://www.gnome-look.org/p/2035462)

# remove GDM logo
* переименовать /usr/share/pixmaps/fedora-gdm-logo.png на fedora-gdm-logo-old.png
* заменить на [этот файл](https://github.com/RomanVoynich/notes/blob/main/fedora-gdm-logo.png)

