# Заметки об экспорте данных из GraphicsGale

[![en](https://img.shields.io/badge/lang-en-red.svg)](exporting-data-from-graphics_gale-(en))
[![ru](https://img.shields.io/badge/lang-ru-green.svg)](exporting-data-from-graphics_gale-(ru))

<p align="center">
<img alt="Logo" src="https://github.com/nklbdev/godot-4-importality/assets/7024016/e0e1d2fc-4686-42ce-bec1-6cc3dc13f4e1" />
</p>

[GraphicsGale](https://graphicsgale.com) - это довольно старый, но в узких круга все ещё популярный pixel-art редактор, созданный японскими разработчиками. Он поддерживает:

- Множество вариантов кодирования глубины цвета от 1 бита до 32
- Шкалу кадров
- Слои, которые в отличие от остальных редакторов не сквозные, а индивидуальные для каждого кадра

В GraphicsGale нет поддержки CLI (Command Line Interface) - интерфейса командной строки, по этому его невозможно использовать для экспорта данных. В плагине реализован алгоритм чтения файлов `*.gal`, который на данный момент далёк от идеала, и не поддерживает некоторые функции (например, прозрачность слоёв в индексированных цветах, использующую [дизеринг](https://ru.wikipedia.org/wiki/%D0%94%D0%B8%D0%B7%D0%B5%D1%80%D0%B8%D0%BD%D0%B3) вместо альфа-канала)

<p align="center">
<img alt="Logo" src="https://github.com/nklbdev/godot-4-importality/assets/7024016/0a91176e-e9a1-4769-9349-5aca19a8d462" />
</p>


