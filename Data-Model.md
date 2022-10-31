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

***

Пусть количество USER = A, количество SCOOTER и TECH_CARD = B, количество TRIP = C,  количество WAREHOUSE = D, количество UNLOADING_AREA = E, количество  WAREHOUSE_LOG и MAINTENANCE_LOG = F. 
Тогда общий объем данных будет = 181A + 131B + 21C + D + 116E + 109F
А чистый будет = 181A + 131B + 20С + D + 116E + 109F
Выразим соотношения через количество поездок. В-среднем на один самокат придется 15 поездок, на одного пользователя - 1/3 самоката (пользователей больше, чем самокатов, т.к. люди катаются в разное время), на один склад приходится 30 самокатов, на одну площадку выгрузки приходится по 5 самокатов, а на каждые 10 поездок приходится 1 ТО.

Итого получаем A=5C, B=15С, D=0.5С, E=3С, F=0.1C

Тогда избыточность модели будет: 3250.4C/3249.4C = 1.0003

Увеличение количества объектов любой из сущностей приведет лишь к линейному росту

***

Запросы к модели с помощью которых реализуются сценарии использования

* Запрос на поиск пользователя с соответствующим логином и паролем:
MATCH (user:USER {login:enteredLogin, password:enteredPassword})
RETURN user;

* Получить информацию о доступных самокатах
MATCH (sc:SCOOTER {status=1})
RETURN sc.coordinate_x, sc.coordinate_y, sc.battery, sc.number;

* Арендовать выбранный самокат
MATCH (sc:SCOOTER {number:chosenOne})
MATCH (user:USER {login:currLogin})
CREATE (trip:TRIP {time_start:currSecond})
CREATE (trip)-[:USED]→(sc)
CREATE (user)-[:TRAVELLED]->(trip)
SET sc.status=2, trip.status=1
RETURN trip.time_start, sc

* Завершить поездку на выбранном самокате
MATCH (sc:SCOOTER {number:chosenOne})
MATCH (user:USER {login:currLogin})
MATCH (trip:TRIP {time_start:currStartTime})←[:TRAVELLED]-(user)
SET trip.time_end=currSecond, trip.status=0, trip.cost=value, sc.status=1

* Поиск по адресу
MATCH (sc:SCOOTER {status=1})
RETURN sc.coordinate_x, sc.coordinate_y, sc.battery, sc.number;

* Добавление/редактирование самоката
MATCH (user:USER {login:currLogin})
MERGE (sc:SCOOTER {status:4, number:enteredNumber})
MERGE (user)-[:HAS_NOW]->(sc)
MERGE (techCard:TECH_CARD)-[:TALKS_ABOUT]->(sc)
SET techCard.creationYear=currYear,  techCard.manufacturer=enteredManufacturer, techCard.maxPowerCapacity=enteredValue, techCard.mileage=0
CREATE (logM:MAINTENANCE_LOG {message:”text”})
CREATE (logW:WAREHOUSE_LOG {action_type:1,  creation_time:currTime})
CREATE (logM)-[:ATTACHED_TO]->(techCard)
CREATE (logW)-[:ATTACHED_TO]->(techCard)
CREATE (user)-[:CREATED]->(logM)
CREATE (user)-[:CREATED]->(logW)

* Выгрузка на площадку
MATCH (area:UNLOADING_AREA {address:chosenAddress})
MATCH (sc:SCOOTER {status:4})
RETURN area

* для всех выбранных скутеров выполнить:
MATCH (sc:SCOOTER {number:currNumber})←[pointer:HAS_NOW]-(user:USER {login:currLogin})
SET sc.coordinate_x=area.coordinate_x, sc.coordinate_y=area.coordinate_y, sc.status=1, sc.battery=100
DELETE  pointer

* Фильтры поиска:
MATCH (clients:USER)
RETURN clients
MATCH (client:USER {name:chosenName})
RETURN client

MATCH (sc:SCOOTER)
RETURN sc
MATCH (sc:SCOOTER {number:chosenNumber})
RETURN sc

MATCH (wh:WAREHOUSE)
RETURN wh
MATCH (wh:WAREHOUSE {numberOfWarehouse:chosenNumber})
RETURN wh

MATCH (areas:UNLOADING_AREA)
RETURN areas
MATCH (areas:UNLOADING_AREA {address:chosenAddress})
RETURN areas

* пользователи у которых давно не было поездок
MATCH (users: USER) -[:TRAVELLED]→(trip:TRIP)
WHERE trip.time_end < ourConstValue
RETURN users
LIMIT 5

* самые далекие самокаты
MATCH (sc: SCOOTER)
RETURN sc
ORDER BY sc.coordinate_x DESC
LIMIT 5


Количество запросов для совершения юзкейсов не зависит от числа объектов в БД и прочих параметров

Не было задействовано никаких дополнительных коллекций


# Реляционная модель

![](https://github.com/moevm/nosql2h22-scooter/blob/main/dataModel/sql_model.jpg)

Список сущностей модели:
1. USERS – таблица с пользователями
* id – первичный ключ (INT(10) – 4 байта)
* name – имя (CHAR(50) - 50 байт)
* phone – номер телефона (CHAR(15) - 15 байт)
* login – логин (CHAR(50) - 50 байт)
* password – пароль (CHAR(50) - 50 байт)
* type – тип пользователя (TINYINT(3) - 1 байт)
Итого: 170 байт
2. TRIPS – таблица с поездками
* id – первичный ключ (INT(10) – 4 байта)
* time_start – время начала поездки (BIGINT(10) – 8 байт)
* time_end – время конца поездки (BIGINT(10) – 8 байт)
* cost – итоговая стоимость поездки (INT(10) – 4 байта)
* status – текущее состояние поездки (TINYINT(3) - 1 байт)
* ID_scooter — внешний ключ (INT(10) – 4 байта)
* ID_user — внешний ключ (INT(10) – 4 байта)
Итого: 33 байт
3. SCOOTERS – таблица с информацией о состояниях самокатов
* id – первичный ключ (INT(10) – 4 байта)
* ID_worker – внешний ключ (INT(10) – 4 байта)
* number – уникальный номер самоката (TINYINT(3) - 1 байт)
* battery – процент зарядки (TINYINT(3) - 1 байт)
* coordinate_x – координата местоположения (BIGINT(10) – 8 байт)
* coordinate_y – координата местоположения (BIGINT(10) – 8 байт)
* status – текущее статус задействованности самоката (TINYINT(3) - 1 байт)
Итого: 27 байт
4. TECH_CARDS – техническая информация о конкретном самокате
* id – первичный ключ (INT(10) – 4 байта)
* ID_scooter — внешний ключ (INT(10) – 4 байта)
* creationYear – год создания самоката (INT(10) – 4 байта)
* manufacturer – производитель (CHAR(50) – 50 байт)
* maxPowerCapacity – максимальная мощность самоката (INT(10) – 4 байта)
* mileage – километраж (INT(10) – 4 байта)
Итого: 70 байт
5. WAREHOUSES – информация о складе самокатов
* id – первичный ключ (INT(10) – 4 байта)
* ID_scooter — внешний ключ (INT(10) – 4 байта)
* numberOfWarehouse – номер склада (TINYINT(3) - 1 байт)
Итого: 9 байт
6. UNLOADING_AREAS – информация о расположении площадки выгрузки самокатов
* id – первичный ключ (INT(10) – 4 байта)
* coordinate_x – координата местоположения (BIGINT(10)  – 8 байт)
* coordinate_y – координата местоположения (BIGINT(10)  – 8 байт)
* address – адрес (CHAR(50) – 50 байт)
Итого: 70 байт
7. WAREHOUSE_LOGS – информация о добавлении/удалении самокатов со склада
* id – первичный ключ (INT(10) – 4 байта)
* ID_worker — внешний ключ (INT(10) – 4 байта)
* ID_warehouse — внешний ключ (INT(10) – 4 байта)
* ID_techCard — внешний ключ (INT(10) – 4 байта)
* action_type – тип активности (добавление/удаление) (TINYINT(3) - 1 байт)
* creation_time — момент создания лога (BIGINT(10) – 8 байт)
Итого: 21 байт
8. MAINTENANCE_LOGS – информация о результатах техобслуживании конкретного самоката
* id – первичный ключ (INT(10) – 4 байта)
* ID_worker — внешний ключ (INT(10) – 4 байта)
* ID_scooter — внешний ключ (INT(10) – 4 байта)
* message – информация по результатам ТО (CHAR(50) – 50 байт)
Итого: 62 байт
В итоге всего: 474 байт

Общий объем данных будет = 170A + 97B + 33C + 21D + 70E + 83F
А чистый будет = 166A + 81B + 21С + 9D + 66E + 59F
Избыточность модели будет: 2566.8C/2274.4C = 1.1286

Увеличение количества объектов в любой из таблиц приведет лишь к линейному росту

***

* Вход
SELECT * FROM users WHERE login=enteredValue AND password=enteredPassword

* Получить информацию о доступных самокатах
SELECT * FROM scooters WHERE status=1

* Арендовать выбранный самокат
INSERT INTO trips VALUES (‘currTime’, ‘0’, ‘0’, ’1’, ‘currScooterID’, ‘currUserID’)
UPDATE scooters
SET status=2
WHERE status=1;

* Завершить поездку на выбранном самокате
UPDATE trips
SET status=0, timeEnd=currTime, cost=value
WHERE status=1;
UPDATE scooters
SET status=1
WHERE status=2;

* Поиск по адресу
SELECT * FROM scooters WHERE status=1


*** 

# Сравнение моделей

По занимаемой памяти Neo4j уступает SQL, но у Neo4j благодаря ее структуре почти нулевая избыточность. В примере разница в памяти обеспечивается тем, что в sql тип CHAR занимает 1 байт, а в Neo4j – два. Если не учитывать при подсчете CHAR, то SQL занимает больше места, чем Neo4j, это связано с тем, что SQL имеет большие накладные расходы из-за дублирования информации

***

# Вывод:

SQL имеет большое дублирование информации, больший расход места (если не учитывать CHAR) и большее среднее время отклика, но зато он обычно требует меньшее количество запросов по сравнению с Neo4j



