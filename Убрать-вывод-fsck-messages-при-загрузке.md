
1.     Open Terminal (You will have to be logged in as root)
2.     Type: sudo -i (type your administrator password)
3.     Type: echo FRAMEBUFFER=y > /etc/initramfs-tools/conf.d/splash
4.     Type: update-initramfs -u
5.     Type: exit (to log out as root).
6.     Close your terminal and reboot your computer.
