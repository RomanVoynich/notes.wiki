Итак, если вы хотите зашифровать свою домашнюю папку с помощью fscrypt на уже установленной операционке с файловой системой ext4 :

1. Включаем флаг шифрования на вашем устройстве
```bash
tune2fs -O encrypt /dev/ваш диск
```

2. Устанавливаем инструменты для управления fscrypt и PAM модуль
```bash
apt install fscrypt libpam-fscrypt
```

3. Создаем нового пользователя (например user1)и включаем его в группу sudo. Так как мы далее будем проводить манипуляции с нашей домашней папкой, то делать это лучше всего из под другого пользователя. Завершаем сеанс нашего основного пользователя (например user0) и заходим нашим новым пользователем (user1). Дальше все действия выполняем под ним.
4. Настраиваем fscrypt
```bash
user1@laptop:# sudo fscrypt setup
```
будет создан конфигурационный файл
```bash
Created global config file at "/etc/fscrypt.conf".
```
и файл метаданных
```bash
Metadata directories created at "/.fscrypt"
```
на запрос создания файла метаданных в корне ./ нажимаем Y
5. Создаем новую домашнюю папку user0-new 
```bash
user1@laptop:# sudo mkdir /home/user0-new
```
6. Включаем шифрование этой папки
```bash
user1@laptop:# sudo fscrypt encrypt /home/user0-new --user=user0(ваш основной пользователь)
```
7. В появившемся диалоге выбираем 1. Т.е для дешифровки папки будет использоватся ваш пароль для логина в системе. И вводим пароль вашего основного пользователя(user0)
```bash
The following protector sources are available:
1 - Your login passphrase (pam_passphrase)
2 - A custom passphrase (custom_passphrase)
3 - A raw 256-bit key (raw_key)
Enter the source number for the new protector [2 - custom_passphrase]: 1

IMPORTANT: Before continuing, ensure you have properly set up your system for
           login protectors.  See
           https://github.com/google/fscrypt#setting-up-for-login-protectors

Enter login passphrase for user0:
"user0-new" is now encrypted, unlocked, and ready for use.
```
8. Все папка создана и зашифрована. Теперь копируем в нее все данные из старой домашней папки
```bash
user1@laptop:#sudo cp -a -T /home/user0 /home/user0-new
```
9. Переименовываем старую домашнюю папку
```bash
user1@laptop:# sudo mv user0 user0.beckup
```
10. Переименовываем новую шифрованную домашнюю папку
```bash
user1@laptop:# sudo mv user0-new user0
```

Все готово. Перезагружаемся и заходим вашим основным пользователем (user0). Если все нормально, то удаляем нового пользователя и папку с бекапом (user0.backup).