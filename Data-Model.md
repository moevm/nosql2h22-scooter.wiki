# Нереляционная модель

![](https://github.com/moevm/nosql2h22-scooter/blob/main/dataModel/neo4j_model.png)

![](https://github.com/moevm/nosql2h22-scooter/blob/main/dataModel/labels_neo4j.png)

![](https://github.com/moevm/nosql2h22-scooter/blob/main/dataModel/relations_neo4j.png)
***
## Список сущностей модели:
1. USER – информация о пользователе
  * name – имя (String - 50*2 байта)
  * phone – номер телефона (String - 15*2 байт)
  * login – логин (String - 50*2 байта)
  * password – пароль (String - 50*2 байта)
  * type – тип пользователя (byte - 1 байт)
Итого: 181 байт
2. TRIP – информация о поездке
  * time_start – время начала поездки (long – 8 байт)
* time_end – время конца поездки (long – 8 байт)
* cost – итоговая стоимость поездки (int – 4 байта)
* status – текущее состояние поездки (byte - 1 байт)
Итого: 21 байт
3. SCOOTER – информация о состоянии самоката
* number – уникальный номер самоката (byte - 1 байт)
* battery – процент зарядки (byte - 1 байт)
* coordinate_x – координата местоположения (double – 8 байт)
* coordinate_y – координата местоположения (double – 8 байт)
* status – текущее статус задействованности самоката (byte - 1 байт)
Итого: 19 байт
4. TECH_CARD – техническая информация о конкретном самокате
* creationYear – год создания самоката (int – 4 байта)
* manufacturer – производитель (String - 50*2 байта)
* maxPowerCapacity – максимальная мощность самоката (int – 4 байта)
* mileage – километраж (int – 4 байта)
Итого: 112 байт
5. WAREHOUSE – информация о складе самокатов
* numberOfWarehouse – номер склада (byte - 1 байт)
Итого: 1 байт
6. UNLOADING_AREA – информация о расположении площадки выгрузки самокатов
* coordinate_x – координата местоположения (double – 8 байт)
* coordinate_y – координата местоположения (double – 8 байт)
* address – адрес (String - 50*2 байта)
Итого: 116 байт
7. WAREHOUSE_LOG – информация о добавлении/удалении самокатов со склада
* action_type – тип активности (добавление/удаление) (byte - 1 байт)
* creation_time — момент создания лога (long – 8 байт)
Итого: 9 байт
8. MAINTENANCE_LOG – информация о результатах техобслуживании конкретного самоката
* message – информация по результатам ТО (String - 50*2 байта)
Итого: 100 байт
В итоге всего 558 байт

Все связи между сущностями не имели полей, поэтому примем их размер за 0 байт
