В Linux раскладки будут доступны из коробки, начиная с пакета **xkeyboard-config-2.37** (Версия 1.4 с пакета **xkeyboard-config-2.36**). Для установки в Debian 12, Ubuntu 21.10 и ниже достаточно установить пакет **xkb-ruchey_\<version\>_all.deb**. В пакете используется автоматический патчер, который добавляет раскладку даже после обновления пакета XKB.

#### Для применения раскладок в KDE
Необходимо добавить сами раскладки. И указать использование клавиши AltGr (правый Alt) для **третьего уровня**. 

> ![изображение](https://user-images.githubusercontent.com/38563625/154351878-243e5ed8-cc5c-4a70-8f62-9a9b0083fdea.png)

#### Для применения раскладок в консоли 
Необходимо изменить файл "_/etc/default/keyboard_":
<pre>
XKBMODEL="pc104"
XKBLAYOUT="ru,ru"
XKBVARIANT="ruchey_latin,ruchey_cyrillic"
XKBOPTIONS="grp:caps_toggle,lv3:ralt_switch,grp_led:scroll"
BACKSPACE="guess"
</pre>

Где "grp:caps_toggle" - это метод переключения, а "lv3:ralt_switch" - это использование клавиши AltGr (правый Alt) для третьего уровня.
Методы переключения можно посмотреть командой <code>localectl list-x11-keymap-options</code>.

После изменения файла выполнить команду: <code>update-initramfs -u</code>. В Debian/Ubuntu лучше выполнить: <code>dpkg-reconfigure -phigh console-setup</code>.

#### Для применения раскладок в initramfs
Необходимо изменить файл: "_/etc/initramfs-tools/initramfs.conf_":
<pre>
KEYMAP=y
</pre>

После изменения файла выполнить команду: <code>update-initramfs -u</code>