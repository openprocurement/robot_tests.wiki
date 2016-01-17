# Robot тести до системи електронних закупівель ProZorro

Репозиторій robot_tests містить тести до системи електронних закупівель [ProZorro](http://prozorro.org), що призначені для перевірки правильності роботи центральної бази даних та майданчиків.

У системі передбачено три ролі користувачів:
* замовник
* постачальник
* спостерігач

Користувачі мають можливість працювати з тендерами за допомогою різних майданчиків. Функціонал і графічний інтерфейс майданчиків відрізняється. Тести дозволяють перевірити будь-яку комбінацію користувачів - як на одному майданчику, так і на різних. Тести перевіряють усі аспекти роботи з системою - від оголошення до визначення переможця.

## Встановлення тестів

Для роботи тестів потрібні:
* Python 2.7
* Git
* GCC
* Development-версії Python 2.7, libyaml, libjpeg, zlib
* Рекомендовано використовувати virtualenv

Щоб встановити їх для Fedora:
```
sudo dnf install python2-devel git gcc libyaml-devel libjpeg-devel zlib-devel
```
Для openSUSE і інших RPM-дистрибутивів список пакетів такий самий, але замість `dnf` використовується інший пакетний менеджер, наприклад, `zypper`. Також пакет `python2-devel` може називатись `python-devel`.

Для Debian і похідних дистрибутивів (Ubuntu, Mint):
```
sudo apt-get install python2.7-dev git gcc libyaml-dev libjpeg-dev libz-dev
```

Для встановлення тестів:

1. Завантажте репозиторій з кодом: `git clone https://github.com/openprocurement/robot_tests.git`

2. Перейдіть в теку robot_tests, яку ви завантажили та виконайте:

```
python2 bootstrap.py
bin/buildout
```

Система Buildout завантажить компоненти та встановить усе необхідне для запуску тестів.

Також виконання `bin/buildout` буває потрібним після оновлення пакету з Git, зокрема, коли змінюються версії залежностей.

Якщо ви отримуєте помилку, пов'язану з HTTPS/SSL, встановіть в системі пакет `ca-certificates`.

## Запуск тестів

Для запуску виконайте:

`bin/openprocurement_tests`

Якщо запустити тести без аргументів, то виконується тестування ЦБД на _**пісочниці**_ за допомогою доступу до API.

За допомогою аргументів скрипт openprocurement_tests дає змогу перевизначити користувачів для ролей в тестах. Це дозволяє протестувати не лише ЦБД, але й різні майданчики. Запуск тестів виглядатиме так:

`bin/openprocurement_tests -v broker:BrokerName -v role:RoleName`

Тут `BrokerName` – ім'я майданчика, що тестується, і `RoleName` – ім'я ролі, яка тестується на цьому майданчику. Решта ролей при цьому працюють безпосередньо з API.

Доступні ролі: `tender_owner`, `provider`, `provider1`, `viewer`. Якщо вказати лише майданчик, то для нього автоматично буде вибрана роль `viewer`. Зверніть увагу: імена ролей і майданчиків чутливі до регістру.

За замовчуванням виконуються всі наявні test suite. Щоб вибрати test suite, використовуйте опцію `-s`:

`bin/openprocurement_tests -s singleItemTender -s meatTender`

В цьому прикладі буде виконано `singleItemTender.robot` і `meatTender.robot`.

## Структура файлів і каталогів

В кореневому каталозі і каталозі `op_robot_tests/` знаходяться службові файли, потрібні для запуску пакету. В каталозі `op_robot_tests/tests_files/` знаходяться основні дані – тестові сценарії, бібліотеки ключових слів, опис майданчиків, дані про користувачів тощо. Всі шляхи, наведені нижче, слід шукати в `op_robot_tests/tests_files/`.

Конфігурація тестів відбувається в [YAML](https://uk.wikipedia.org/wiki/YAML) файлах.

## Користувачі

Для повноцінного тестування майданчик мусить додати чотирьох користувачів:
* одного замовника -  `tender_owner`
* двох постачальників - `provider`, `provider1`
* одного глядача (може бути анонімним) - `viewer`

Усіх користувачів, що можуть бути задіяні в тестах, потрібно описати в файлі [data/users.yaml](https://github.com/openprocurement/robot_tests/blob/master/op_robot_tests/tests_files/data/users.yaml).

#### Структура users.yaml

У корені файла є словник `users`, який містить у собі усіх користувачів.
Елементами словника users є користувачі, де описано їх дані у вигляді зіставлення, як описано тут: https://uk.wikipedia.org/wiki/YAML#Зіставлення+імені+та+значення

Обов’язковим є поле `broker` - майданчик, до якого належить користувач.

Також користувач може містити відомості про його переглядач, розмір вікна, лоґін в майданчик та будь-які інші дані необхідні для тесту.

#### Приклад

    users:
        Demo_Owner:
            username: demo0
            password: Password1
            broker: Demo
        Demo_User:
            broker: Demo
            username: demo1
            password: openproc
            browser:  chrome
            size:  [640, 450]
        Demo_User1:
            broker: Demo
            username: demo2
            password: pwd1234
            browser:  firefox
        Demo_Viewer:
            broker: Demo
            browser:  firefox

## Майданчики

Опис майданчика здійснюється в файлі [data/brokers.yaml](https://github.com/openprocurement/robot_tests/blob/master/op_robot_tests/tests_files/data/brokers.yaml).

#### Структура brokers.yaml

У корені файла міститься список усіх майданчиків, а також словник `Default`, який містить значення за замовчуванням.
В описі майданчика обов’язково містяться поля:
* `keywords_file`, значенням якого є назва бібліотеки ключових слів (реалізації тестів) майданчика. Ця назва відповідає імені файла без розширення `.robot` в каталозі `brokers/`,
* `roles` — словник, у якому для кожної ролі встановлюється ім'я користувача з файла `data/users.yaml`.

Необов'язкові поля:
* `timeout_on_wait` — максимальний час очікування на відповідь від майданчика, період синхронізації з ЦБД.
* `period_interval` — інтервал між періодами в хвилинах. За допомогою цього числа можливо регулювати, як довго будуть тривати періоди тендера.

Якщо необов'язкове поле присутнє, то воно використовується, інакше береться значення за замовчуванням із словника `Default`.

Детальніше про бібліотеку тестів майданчика в розділі [Перелік ключових слів](https://github.com/openprocurement/robot_tests/wiki/%D0%9F%D0%B5%D1%80%D0%B5%D0%BB%D1%96%D0%BA-%D0%BA%D0%BB%D1%8E%D1%87%D0%BE%D0%B2%D0%B8%D1%85-%D1%81%D0%BB%D1%96%D0%B2)

#### Приклад

    Default:
        period_interval: 10
        timeout_on_wait: 7
    Demo:
        keywords_file: demo_broker
        timeout_on_wait: 4
        roles:
            tender_owner: Demo_Owner
            provider: Demo_Provider
            provider1: Demo_Provider1
            viewer: Demo_Viewer
    BoringBroker:
        keywords_file: boring_br
        roles:
            tender_owner: Boring_Boss
            viewer: Boring_Viewer

В цьому прикладі для брокера `BoringBroker` не задані користувачі для ролей `provider` і `provider1`, тому через цей майданчик неможливо буде здійснити дії, для яких потрібні ці користувачі (наприклад, подати цінову пропозицію).