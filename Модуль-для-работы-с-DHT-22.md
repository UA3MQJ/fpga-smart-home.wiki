Модуль чтения данных с DHT-22
На вход должен быть подан тактовый сигнал 1 МГц. И сигнал 1 раз в 5 секунд для старда обмена с DHT-22.

Файл в дереве исходных кодов [Humidity.v](https://github.com/UA3MQJ/fpga-smart-home/blob/master/Humidity.v)

Линия Data_H должна быть подключена к INOUT выводу ПЛИС (bidir). На MAX ii тип вывода должен быть установлен - CMOS 3.3V

[Схема подключения датчика к ПЛИС](https://github.com/UA3MQJ/fpga-smart-home/wiki/%D0%A1%D1%85%D0%B5%D0%BC%D0%B0-%D0%BF%D0%BE%D0%B4%D0%BA%D0%BB%D1%8E%D1%87%D0%B5%D0%BD%D0%B8%D1%8F-DHT-22)