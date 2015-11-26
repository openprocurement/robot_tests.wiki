# Robot тести до системи електронних закупівель ProZorro

Репозиторій robot_tests містить тести до системи електронних закупівель [ProZorro](http://prozorro.org), що призначені для перевірки правильності роботи центральної бази даних та майданчиків.

У системі передбачено три ролі користувачів:
* замовник
* постачальник
* спостерігач

Користувачі мають можливість працювати з тендерами за допомогою різних майданчиків. Функціонал і графічний інтерфейс майданчиків відрізняється. Тести дозволяють перевірити будь-яку комбінацію користувачів - як на одному майданчику, так і на різних. Тести перевіряють усі аспекти роботи з системою - від оголошення до визначення переможця.

## Встановлення тестів

Для роботи тестів потрібно:
* Python 2.7
* Рекомендовано використовувати virtualenv

Для встановлення тестів:

1. Завантажте репозторій https://github.com/openprocurement/robot_tests:

`git clone https://github.com/openprocurement/robot_tests.git`

2. Перейдіть в теку robot_tests, яку ви завантажили та виконайте:

`python bootstrap.py`

`bin/buildout`

Система Buildout завантажить компоненти та встановить усе необхідне для запуску тестів.

## Запуск тестів
Для запуску виконайте:

`bin/openprocurement_tests`

Якщо запустити тести без аргументів, то виконується тестування ЦБД на _**пісочниці**_ за допомогою API доступу.

Скрипт openprocurement_tests дає змогу перевизначити користувачів для ролей в тестах. Це дозволяє протестувати не лише ЦБД, але й різні майданчики. Запуск тестів виглядатиме так:

`bin/openprocurement_tests -v role:User -v other_role:some_User`

Доступні ролі: `tender_owner`, `provider`, `provider1`, `viewer`

Конфігурація тестів відбувається в YAML файлах https://uk.wikipedia.org/wiki/YAML

## Користувачі

Для повноцінного тестування майданчик мусить додати 4-ох користувачів:
* одного замовника -  `tender_owner`
* двох постачальників - `provider`, `provider1`
* одного глядача (може бути анонімним) - `viewer`

Усіх користувачів, що можуть бути задіяні в тестах, потрібно описати в файлі [data/users.yaml](https://github.com/openprocurement/robot_tests/blob/master/op_robot_tests/tests_files/data/users.yaml).

### Структура
У корені файла є словник `users`, який містить у собі усіх користувачів.
Елементами словника users є користувачі, де описано їх дані у вигляді зіставлення, як описано тут: https://uk.wikipedia.org/wiki/YAML#Зіставлення+імені+та+значення

Обов’язковим є поле `broker` - майданчик, до якого належить користувач.
Відповідний майданчик потрібно описати в файлі [data/brokers.yaml](https://github.com/openprocurement/robot_tests/blob/master/op_robot_tests/tests_files/data/brokers.yaml).

Також користувач може містити відомості про його переглядач, розмір вікна, логін в майданчик та будь-які інші дані необхідні для тесту.
### Приклад

    users:
        Demo_Owner:
            username: demo0
            broker: Demo
        Demo_User:
            broker: Demo
            username: demo1
            browser:  chrome
            size:  [640, 450]
        Demo_User1:
            broker: Demo
            username: demo2
            browser:  firefox
        Demo_Viewer:
            broker: Demo
            browser:  firefox


Обов’язковим є поле `broker` - майданчик до якого належить користувач.

## Майданчики
Опис майданчика здійснється в файлі [data/brokers.yaml](https://github.com/openprocurement/robot_tests/blob/master/op_robot_tests/tests_files/data/brokers.yaml).

### Структура
У корені файла міститься список усіх майданчиків.
В описі майданчика обов’язково містяться поля:
* `keywords_file`, значенням якого є назва бібліотеки ключових слів (тестів) майданчика, 
* `timout_on_wait` — максимальний час очікування на відповідь від майданчика, період синхронізації з ЦБД.

Детальніше про бібліотеку тестів майданчика в розділі [Перелік ключових слів](https://github.com/openprocurement/robot_tests/wiki/%D0%9F%D0%B5%D1%80%D0%B5%D0%BB%D1%96%D0%BA-%D0%BA%D0%BB%D1%8E%D1%87%D0%BE%D0%B2%D0%B8%D1%85-%D1%81%D0%BB%D1%96%D0%B2)

### Приклад

    Demo:
        keywords_file: demo
        timout_on_wait:  15
    Demo1:
        keywords_file: demo1
        url: http://example.com
        timout_on_wait:  15


