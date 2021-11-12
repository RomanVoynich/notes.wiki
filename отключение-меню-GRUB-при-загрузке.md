Чтобы в случае зависания и последующей жесткой перезагрузки Ubuntu не останавливалась на меню GRUB нужно отключить recordfail.
Эта функция позволяет отследить некорректное завершение загрузки и предотвратить циклическую перезагрузку, останавливая таймер в меню GRUB.
Для того чтобы отключить recordfail редактируем файл /etc/grub.d/00_header. В нем находим кусочек, который формирует проверку recordfail:

`make_timeout ()
{
    cat << EOF
if [ "\${recordfail}" = 1 ]; then
  set timeout=${GRUB_RECORDFAIL_TIMEOUT:--1}
else
  set timeout=${2}
fi
EOF
}`

Заменяем set timeout=${GRUB_RECORDFAIL_TIMEOUT:–1} на set timeout=0:

`make_timeout ()
{
    cat &lt;&lt; EOF
if [[ "\${recordfail}" = 1 ]]; then
  set timeout=0 
else
  set timeout=${2}
fi
EOF
}`

Для того чтобы изменения вступили в силу - запускаем обновление скриптов GRUB: **sudo update-grub**


[ссылка](https://wiki.autosys.tk/linux_faq/%D0%BE%D1%82%D0%BA%D0%BB%D1%8E%D1%87%D0%B0%D0%B5%D0%BC-recordfail-%D0%B2-grub)

