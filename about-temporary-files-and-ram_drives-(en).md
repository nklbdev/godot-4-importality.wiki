# About temporary files and RAM-Drives

[![en](https://img.shields.io/badge/lang-en-red.svg)](about-temporary-files-and-ram_drives-(en))
[![ru](https://img.shields.io/badge/lang-ru-green.svg)](about-temporary-files-and-ram_drives-(ru))

For some source graphics formats (Aseprite/LibreSprite, Krita or Pencil2D), exporting them to an image sequence requires launching the application in which they were made using a console command. Krita and Pencil2D generate a set of numbered `*.png` files. Aseprite/LibreSprite creates an already packaged atlas (sprite sheet). After that, the importer reads and deletes them. The place where they will be created must be specified in the plugin settings.

<p align="center">
<img alt="Settings" src="https://github.com/nklbdev/godot-4-importality/assets/7024016/5995a753-cd2b-46f1-9f96-014977b1297c" />
</p>

Since there are usually quite a lot of frames in animations, many image files will be generated and erased for import. With regular use, this may affect the life time of the SSD. Therefore, I highly recommend using a virtual drive in RAM - the so-called RAM-Drive. When you turn off the computer, the RAM loses all the information stored in it, and this drive will also lose all the contents after a reboot. Therefore, it is convenient to use it for temporary files. In addition, this speeds up the work of the plug-in, because accessing the RAM is much faster than the fastest SSD.

The most famous RAM-Drives:

- [AMD Radeon RAMDisk](http://www.radeonramdisk.com)
- [ImDisk](https://sourceforge.net/projects/imdisk-toolkit)
- [OSFMount](https://www.osforensics.com/tools/mount-disk-images.html)
- [StarWind RAM Disk](https://www.starwindsoftware.com/high-performance-ram-disk-emulator)

### On Linux, you can create a RAM-Drive [with standard tools](https://linuxhint.com/create-ramdisk-linux) using the [`mount`](https://en.wikipedia.org/wiki/mount) command:

- RamFS - dynamically allocates space in RAM for data storage
- TmpFS - allocates one-time the entire amount of memory for the size of the drive

### On MAC-OS ([details](https://gist.github.com/htr3n/344f06ba2bb20b1056d7d5570fe7f596)):

- using the command [`diskutil`](https://ss64.com/osx/diskutil.html)
- [TmpDisk](https://github.com/imothee/tmpdisk)
- [Daemon Tools](https://mac.daemon-help.com/en/images/ram_disk/)
