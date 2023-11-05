# обновляемся
`sudo dnf update`

# добавляем RPM Fusion
* `sudo dnf install https://download1.rpmfusion.org/free/fedora/rpmfusion-free-release-$(rpm -E %fedora).noarch.rpm `
* `sudo dnf install https://download1.rpmfusion.org/nonfree/fedora/rpmfusion-nonfree-release-$(rpm -E %fedora).noarch.rpm`

# ускоряем загрузку пакетов программ
`sudo nano /etc/dnf/dnf.conf`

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

# удаляем ненужные пакеты и репозитарии
* sudo dnf remove libreoffice*
* sudo dnf remove qemu*
* sudo dnf remove gnome-boxes
* sudo dnf remove gnome-calculator-44.0-1.fc38.x86_64 gnome-calendar-44.0-2.fc38.x86_64 gnome-characters-44.0-1.fc38.x86_64 gnome-clocks-44.0-1.fc38.x86_64 gnome-color-manager-3.36.0-9.fc38.x86_64 gnome-connections-44.0-1.fc38.x86_64
* sudo dnf remove gnome-contacts-44.0-1.fc38.x86_64 gnome-maps-44.0-4.fc38.x86_64 gnome-remote-desktop-44.0-1.fc38.x86_64 gnome-tour-44.0-1.fc38.x86_64 gnome-user-docs-44.0-1.fc38.noarch gnome-weather-44.0-1.fc38.noarch 
* sudo dnf remove rhythmbox-3.4.6-7.fc38.x86_64
* sudo dnf remove mediawriter-5.0.6-1.fc38.x86_64
* sudo dnf remove baobab-44.0-1.fc38.x86_64
* sudo dnf remove simple-scan-44.0-1.fc38.x86_64
* sudo dnf remove yelp
* sudo dnf remove cheese
* sudo dnf remove gnome-software
* sudo dnf remove firewalld
* sudo dnf remove httpd
* sudo dnf remove libpinyin
* sudo dnf remove abrt
* sudo dnf remove cups


* sudo rm /etc/yum.repos.d/_copr:copr.fedorainfracloud.org:phracek:PyCharm.repo
* sudo rm /etc/yum.repos.d/google-chrome.repo
* sudo rm /etc/yum.repos.d/rpmfusion-nonfree-nvidia-driver.repo
* sudo rm /etc/yum.repos.d/rpmfusion-nonfree-steam.repo
* sudo rm /etc/yum.repos.d/fedora-updates-testing-modular.repo
* sudo rm /etc/yum.repos.d/fedora-updates-testing.repo

# Зарядка батареи до 80%
sudo nano /sys/class/power_supply/BAT1/charge_control_end_threshold

`80%`

# Аппаратное ускорение видео

Hardware codecs with AMD (mesa)

* sudo dnf swap mesa-va-drivers mesa-va-drivers-freeworld
* sudo dnf swap mesa-vdpau-drivers mesa-vdpau-drivers-freeworld

[source](https://rpmfusion.org/Howto/Multimedia)