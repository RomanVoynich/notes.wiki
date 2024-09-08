apt install davfs2

разрешаем монтировать непривилегированным пользователям - нажимаем ОК в окне

в конфигурационном файле /etc/davfs2/davfs2.conf разкоментируем use_locks и меняем на 0 

генерируем новый пароль для доступа к облаку https://account.mail.ru/user/2-step-auth/passwords/

пароль сохраняем в $HOME/.davfs2/secrets 

в таком виде https://webdav.cloud.mail.ru:443/Backup/cloud example@mail.ru FKh63KgDL4JgDLWJjdJ2

Если в пароле есть пробелы или символы `$^#&`, то пароль нужно взять в двойные кавычки "My WEBDAV pa $$ word".

chmod 600 $HOME/.davfs2/secrets

создаем папку куда будем монтировать mkdir ~/webdav

Редактируем /etc/fstab, добавляем строку:

https://webdav.cloud.mail.ru:443/Backup/cloud /home/user/webdav davfs user,rw,noauto 0 0

добавляем пользователя в группу davfs2:

sudo usermod -a -G davfs2 user

монтируем: mount /home/user/webdav

davfs2 формирует кэш, который может разрастаться /var/cache/davfs2/

[source](https://internet-lab.ru/cloud_mail_ru_webdaw_linux)

