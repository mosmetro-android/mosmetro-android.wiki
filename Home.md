Добро пожаловать в Wiki приложения "Wi-Fi в метро"! Здесь постепенно накапливается информация, связанная  как с самим приложением, так и с настройками различных устройств и решениями проблем.

# Содержание

* [Список поддерживаемых сетей](#Список-поддерживаемых-сетей)

Другие страницы:

* [Отключение Captive Portal](https://github.com/TheDrHax/mosmetro-android/wiki/Отключение-Captive-Portal)
* [Проблемы с Xiaomi и MiUI](https://github.com/TheDrHax/mosmetro-android/wiki/Проблемы-с-Xiaomi-и-MiUI)

# Список поддерживаемых сетей

| Название сети | Провайдер | Где применяется | ? | Ветка | Алгоритм |
| --- | --- | --- | --- | --- | --- |
| MosMetro_Free | [МаксимаТелеком](http://maximatelecom.ru/ru#/) | Метро | :white_check_mark: | master | [MosMetro](https://github.com/TheDrHax/mosmetro-android/blob/master/src/pw/thedrhax/mosmetro/authenticator/networks/MosMetro.java) |
| AURA | [МаксимаТелеком](http://maximatelecom.ru/ru#/) | Метро | :white_check_mark: | master | [MosMetro](https://github.com/TheDrHax/mosmetro-android/blob/master/src/pw/thedrhax/mosmetro/authenticator/networks/MosMetro.java) | 
| MosMetro_Free | [NetByNet](http://www.netbynet.ru) | МЦК | :white_check_mark: | master | [MosMetro](https://github.com/TheDrHax/mosmetro-android/blob/master/src/pw/thedrhax/mosmetro/authenticator/networks/MosMetro.java) |
| MosGorTrans_Free | [NetByNet](http://www.netbynet.ru) | Автобусы | :large_blue_circle: | experimental | [MosGorTrans](https://github.com/TheDrHax/mosmetro-android/blob/experimental/src/pw/thedrhax/mosmetro/authenticator/networks/MosGorTrans.java) |
| MosGorTrans_Free | [Enforta](http://www.enforta.ru/) | Остановки | :no_entry: |   |   |

:white_check_mark: Поддерживается; :large_blue_circle: Тестируется; :no_entry: Не поддерживается.