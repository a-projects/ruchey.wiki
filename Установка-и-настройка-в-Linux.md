В Linux раскладки будут доступны из коробки, начиная с пакета **xkeyboard-config-2.37** (Версия 1.4 с пакета **xkeyboard-config-2.36**). Для установки в Debian 12, Ubuntu 21.10 достаточно установить пакет **xkb-ruchey_\<version\>_all.deb**. В пакете используется автоматический патчер, который добавляет раскладку даже после обновления пакета XKB.

#### Для применения раскладок в UI
Необходимо добавить сами раскладки. И указать использование клавиши AltGr (правый Alt) для **третьего уровня**.
При проблемах с набором убедитесь, что клавиша «Compose» отключена или не является AltGr (правый Alt).

**Gnome:**

> ![изображение](https://user-images.githubusercontent.com/38563625/189498138-2942e6ea-37b6-4808-b073-d646cd750ec8.png)

**KDE**

> ![изображение](https://user-images.githubusercontent.com/38563625/189497893-b681a842-e985-4873-8b7d-2488ae9e3ea3.png)


#### Для применения раскладок в консоли 
Необходимо изменить файл "_/etc/default/keyboard_":
<pre>
XKBMODEL="pc104"
XKBLAYOUT="ru,ru"
XKBVARIANT="ruchey_en,ruchey_ru"
XKBOPTIONS="grp:caps_toggle,lv3:ralt_switch,grp_led:scroll"
BACKSPACE="guess"
</pre>

Где "grp:caps_toggle" - это метод переключения, а "lv3:ralt_switch" - это использование клавиши AltGr (правый Alt) для третьего уровня.
Методы переключения можно посмотреть командой <code>localectl list-x11-keymap-options</code>.

После изменения файла выполнить:
 - в Debian/Ubuntu команду: <code>dpkg-reconfigure -phigh console-setup</code>
 - для остальных команду: <code>update-initramfs -u</code>

#### Для применения раскладок в initramfs
Необходимо изменить файл: "_/etc/initramfs-tools/initramfs.conf_":
<pre>
KEYMAP=y
</pre>

После изменения файла выполнить команду: <code>update-initramfs -u</code>