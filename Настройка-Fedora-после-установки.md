# обновляемся
`sudo dnf update`

# добавляем RPM Fusion
`sudo dnf install https://download1.rpmfusion.org/free/fedora/rpmfusion-free-release-$(rpm -E %fedora).noarch.rpm `
`sudo dnf install https://download1.rpmfusion.org/nonfree/fedora/rpmfusion-nonfree-release-$(rpm -E %fedora).noarch.rpm`

# ускоряем загрузку пакетов программ
`sudo nano /etc/dnf/dnf.conf`
---------------------------------------
[main]

gpgcheck=True

installonly_limit=3

clean_requirements_on_remove=True

best=False

skip_if_unavailable=True

fastestmirror=true

deltarpm=true

max_parallel_downloads=10
---------------------------------------

`sudo dnf update --refresh`

# убираем защиту от уязвимостей типа Спектр и прочих 

`sudo nano /etc/default/grub `

GRUB_CMDLINE_LINUX="rhgb quiet mitigations=off"

`sudo grub2-mkconfig -o /etc/grub2.cfg`

# установка кодеков в Fedora
`sudo dnf groupupdate multimedia sound-and-video`
кодеки для браузера Mozilla Firefox
`sudo dnf install ffmpeg-libs`





