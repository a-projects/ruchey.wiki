Установка производится как обычной программы с помощью _dmg_ или с помощью копирования _сборки_ (bundle) в каталог с системными или пользовательскими раскладками. После выполняется перезагрузка и выбор раскладки с помощью штатных настроек MAC OS.

Установка сборки (bundle) раскладки как системной:
<pre>sudo cp -rf mac-ruchey.bundle /Library/Keyboard\ Layouts/</pre>

Установка сборки (bundle) раскладки как пользовательской:
<pre>sudo cp -rf mac-ruchey.bundle ~/library/Keyboard\ Layouts/</pre>

Удаление раскладки системной:
<pre>sudo rm -rf /Library/Keyboard\ Layouts/mac-ruchey.bundle</pre>

Удаление раскладки пользовательской:
<pre>sudo rm -rf ~/library/Keyboard\ Layouts/mac-ruchey.bundle</pre>

К сожалению другого способа удаления не предусмотрено.
