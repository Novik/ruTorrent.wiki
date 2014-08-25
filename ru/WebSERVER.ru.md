# Настройка веб-серверов

## Введение

  * ruTorrent использует php 5.0, как следствие - Ваш веб-сервер должен поддерживать php данной версии.
  * ruTorrent [взаимодействует с rtorrent через SCGI шлюз](Home.ru#%D0%9A%D0%B0%D0%BA-%D0%BE%D0%BD%D0%BE-%D1%80%D0%B0%D0%B1%D0%BE%D1%82%D0%B0%D0%B5%D1%82). Чтобы обеспечить сие взаимодействие Вы должны иметь:
    * Веб-сервер с модулем `mod_scgi` или аналогичным. Либо
    * Плагин [RPC](PluginRPC.ru). Либо
    * Плагин [HTTPRPC](PluginHTTPRPC.ru).

## Настройка SCGI шлюза

Большинство веб-серверов поддерживают функциональность модуля `mod_scgi` в том или ином виде. Использование данного модуля имеет смысл в случае, если у Вас сравнительно маломощный сервер и широкий канал.
В случае узкого канала наиболее приемлимым решением будет использование плагина [HTTPRPC](PluginHTTPRPC.ru) (однако для роутеров и прочих слабых embedded систем это не вариант).

### Apache

Для [Apache](http://httpd.apache.org/) Вы должны установить модуль [mod_scgi](http://python.ca/scgi/releases/). Способ различен для разных дистрибутивов ОС, например, для ubuntu/debian это делается так:

```
apt-get install libapache2-mod-scgi
```

для FreeBSD - так: 

```
cd /usr/ports/www/mod_scgi && make install clean
```

После чего следует добавить в `apache2.conf` строку

```
LoadModule scgi_module /usr/lib/apache2/modules/mod_scgi.so
```

А в файл настройки виртуального хоста

```
SCGIMount /RPC2 127.0.0.1:5000
```

### Lighttpd

[Lighttpd](http://www.lighttpd.net) имеет встроенный модуль `mod_scgi`, но по умолчанию он отключен. Чтобы подключить, необходимо добавить в конец файла конфигурации строку
```
server.modules += ( "mod_scgi" )
```
или раскомментировать/добавить упоминание данного модуля в существующей секции `server.modules`.

Так же необходимо дописать секцию `scgi.server`:
```
scgi.server = (
        "/RPC2" =>
                ( "127.0.0.1" =>
                        (                
                                "host" => "127.0.0.1",
                                "port" => 5000,
                                "check-local" => "disable"
                        )
                )
        )
```
Если Вы имеете [многопользовательскую установку](Config.ru#%D0%9C%D0%BD%D0%BE%D0%B3%D0%BE%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D1%82%D0%B5%D0%BB%D1%8C%D1%81%D0%BA%D0%B0%D1%8F-%D0%B8-%D0%BE%D0%B4%D0%BD%D0%BE%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D1%82%D0%B5%D0%BB%D1%8C%D1%81%D0%BA%D0%B0%D1%8F-%D1%83%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%BA%D0%B0) ruTorrent и несколько точек монтирования, то данная секция может выглядеть, например, так:
```
scgi.server = (
                "/RPC1"=>
                (
                        "127.0.0.1" =>
                        (
                                "host" => "127.0.0.1",
                                "port" => 5001,
                                "check-local" => "disable"
                        )
                ),
                "/RPC2"=>
                (
                        "127.0.0.1" =>
                        (
                                "host" => "127.0.0.1",
                                "port" => 5002,
                                "check-local" => "disable"
                        ),
                "/RPC3"=>
                (
                        "127.0.0.1" =>
                        (
                                "host" => "127.0.0.1",
                                "port" => 5003,
                                "check-local" => "disable"
                        ),
                "/RPC4"=>
                (
                        "127.0.0.1" =>
                        (
                                "host" => "127.0.0.1",
                                "port" => 5004,
                                "check-local" => "disable"
                        )
                )
)
```

### Cherokee

Если Вы используетете [cherokee-admin](http://cherokee-project.com/doc/other_bundle_cherokee-admin.html), то для конфигурации шлюза достаточно выбрать 
закладку "behavior" для Вашего виртуального сервера, так:

![](https://github.com/Novik/ruTorrent/wiki/images/cherokeescgi1.png)

Нажмите "wizards" и выберите "misc" так:

![](https://github.com/Novik/ruTorrent/wiki/images/cherokeescgi2.png)

и, в завершение, выберите "rtorrent wizard" :

![](https://github.com/Novik/ruTorrent/wiki/images/cherokeescgi3.png)

### Nginx

Nginx версии 0.8.42 (или новее) так же имеет собственный scgi модуль. Конфигурация:

```
location /RPC2 {
  include scgi_params;
  scgi_pass localhost:5000;
}
```

Подробнее см. [документацию](http://wiki.nginx.org/HttpScgiModule).