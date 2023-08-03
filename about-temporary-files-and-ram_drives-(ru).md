# Про временные файлы и накопители в оперативной памяти (RAM-Drive)

[![en](https://img.shields.io/badge/lang-en-red.svg)](about-temporary-files-and-ram_drives-(en))
[![ru](https://img.shields.io/badge/lang-ru-green.svg)](about-temporary-files-and-ram_drives-(ru))

Для некоторых исходных форматов графики (Aseprite/LibreSprite, Krita или Pencil2D) для экспорта их в последовательность изображений требуется запустить приложение, в котором они были сделаны, с помощью консольной команды. Krita и Pencil2D генерируют набор пронумерованных `*.png`-файлов. Aseprite/LibreSprite создает уже упакованный атлас (sprite sheet). После этого импортер прочитывает их и удаляет. Место, где они будут создаваться, нужно указать в настройках плагина.

<p align="center">
<img alt="Settings" src="https://github.com/nklbdev/godot-4-importality/assets/7024016/5995a753-cd2b-46f1-9f96-014977b1297c" />
</p>

Так как кадров в анимациях обычно довольно много, то для импорта будет генерироваться и стираться много файлов изображений. При регулярном использовании это может повлиять на срок службы SSD-накопителя. По этому я очень рекомендую использовать виртуальный накопитель в оперативной памяти - так называемый RAM-Drive. При выключении компьютера оперативная память теряет всю хранившуюся в ней информацию, и этот накопитель тоже потеряет все содержимое после перезагрузки. По этому его удобно использовать для временных файлов. К тому же это ускоряет работу плагина, потому что обращение к оперативной памяти происходит гораздо быстрее, чем самому скоростному SSD.

### Наиболее известные RAM-Drive для Windows:

- [AMD Radeon RAMDisk](http://www.radeonramdisk.com)
- [ImDisk](https://sourceforge.net/projects/imdisk-toolkit)
- [OSFMount](https://www.osforensics.com/tools/mount-disk-images.html)
- [StarWind RAM Disk](https://www.starwindsoftware.com/high-performance-ram-disk-emulator)

### В Linux можно создать RAM-Drive [штатными средствами](https://linuxhint.com/create-ramdisk-linux) с помощью команды [`mount`](https://ru.wikipedia.org/wiki/Mount):

- RamFS - динамически выделяет место в ОЗУ для хранения данных
- TmpFS - выделяет единоразово весь объем памяти под размер накопителя

### В MAC-OS ([подробности](https://gist.github.com/htr3n/344f06ba2bb20b1056d7d5570fe7f596)):

- с помощью команды [`diskutil`](https://ss64.com/osx/diskutil.html)
- [TmpDisk](https://github.com/imothee/tmpdisk)
- [Daemon Tools](https://mac.daemon-help.com/ru/images/ram_disk/)
