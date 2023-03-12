## Удаляем из системы Snap
Смотрим установленные snap приложения

`snap list`

Удаляем приложения по одному

`sudo snap remove --purge firefox`

`sudo snap remove --purge snap-store`

`sudo snap remove --purge gnome-3-38-2004`

Таким же образом удаляем и все остальные приложения, но **snapd** удаляем последним.

Удаляем snapd службу, через apt

`sudo apt remove --auto-remove snapd`

Блокируем возможность случайной установки snap вместе с каким либо приложением. Создаем файл.

`sudo nano /etc/apt/preferences.d/nosnap.pref`

со следующим содержимым

> #To prevent repository packages from triggering the installation of snap,
> 
> #this file forbids snapd from being installed by APT.
>
> Package: snapd
>
> Pin: release a=*
>
> Pin-Priority: -10

Обновляем кэш приложений

`sudo apt update`

Удаляем больше ненужные папки с библиотеками и кэшем.

`rm -rf ~/snap`

`sudo rm -rf /snap /var/snap /var/lib/snapd /var/cache/snapd /usr/lib/snapd`

## Устанавливаем Firefox
`sudo add-apt-repository ppa:mozillateam/ppa`

`sudo apt update`

`sudo apt install -t 'o=LP-PPA-mozillateam' firefox`

## Устанавливаем Gnome Tweaks

`sudo apt install gnome-tweaks`

## Отключаем регистрозависимость при использовании TAB
создаем файл inputrc

`nano ~/ .inputrc`

с содержимым

`set completion-ignore-case on`

## Установка дополнительных кодеков

`sudo apt install ubuntu-restricted-extras`

## не проигрывает mkv файлы стандартным плеером (gnome videos, totem)
`sudo apt remove gstreamer1.0-vaapi`

## GTK темы для приложений flatpack
`sudo flatpak override --filesystem=xdg-config/gtk-4.0`

`sudo flatpak override --filesystem=$HOME/.themes`

`sudo flatpak override --env=GTK_THEME=WhiteSur-Light`