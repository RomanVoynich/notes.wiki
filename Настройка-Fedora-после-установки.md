# обновляемся
`sudo dnf update`

# добавляем RPM Fusion
`sudo dnf install https://download1.rpmfusion.org/free/fedora/rpmfusion-free-release-$(rpm -E %fedora).noarch.rpm `
`sudo dnf install https://download1.rpmfusion.org/nonfree/fedora/rpmfusion-nonfree-release-$(rpm -E %fedora).noarch.rpm`

# ускоряем загрузку пакетов программ
`sudo nano /etc/dnf/dnf.conf`

[main]

gpgcheck=True

installonly_limit=3

clean_requirements_on_remove=True

best=False

skip_if_unavailable=True

fastestmirror=true

deltarpm=true

max_parallel_downloads=10

`sudo dnf update --refresh`

# убираем защиту от уязвимостей типа Спектр и прочих 

`sudo nano /etc/default/grub `

GRUB_CMDLINE_LINUX="rhgb quiet mitigations=off"

`sudo grub2-mkconfig -o /etc/grub2.cfg`

# установка кодеков в Fedora ([RPM Fusion](https://rpmfusion.org/Howto/Multimedia))

`sudo dnf swap ffmpeg-free ffmpeg --allowerasing`

`sudo dnf groupupdate multimedia`

# Настройка FlatHub

`flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo`

`$ flatpak remote-modify --enable flathub`

# удалить поддержку китайского языка

`sudo dnf remove libpinyin`

# удалить Apache

`sudo dnf remove httpd`

# epub-thumbnails
`gnome-epub-thumbnailer`


