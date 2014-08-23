# Plugin Mediainfo

## Описание

Плагин добавляет в контекстное меню файлов закачки пункт "Информация о файле": 

![](ru/images/PluginMediainfo/menu.png)

Воспользовавшись данным пунктом Вы можете посмотреть дополнительную информацию о выбранном файле:

![](ru/images/PluginMediainfo/result.png)

## Дополнительная настройка плагина

Производится в файле `plugins/mediainfo/conf.php`.

 * `$pathToExternals['mediainfo']` - Абсолютный путь к утилите mediainfo.
