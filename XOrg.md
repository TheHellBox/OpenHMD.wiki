# Extended Mode

Nvidia изменила свои драйвера для того что-бы скрывать шлемы от X сервера. Если вам нужно включить их, вы просто можете добавить что то вроде указанного ниже в вашу конфигурацию X сервера. Важная часть это опция "AllowHMD".

```
$ cat /etc/X11/xorg.conf.d/99-HMD.conf 
Section "Device"
    Identifier     "Device0"
    Driver         "nvidia"

    Option "AllowHMD" "yes"
EndSection
```