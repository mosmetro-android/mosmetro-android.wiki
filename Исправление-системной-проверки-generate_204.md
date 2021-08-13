Инструкция ещё находится в процессе написания. Если вы умеете пользоваться ADB, то вот краткое описание метода:

Чтобы применить исправление, запустите `adb shell` и введите там следующие команды:

```
settings put global captive_portal_server google.com
settings put global captive_portal_http_url http://google.com/generate_204
settings put global captive_portal_https_url https://google.com/generate_204
```

Отменить изменения можно так:

```
settings delete global captive_portal_server
settings delete global captive_portal_http_url
settings delete global captive_portal_https_url
```