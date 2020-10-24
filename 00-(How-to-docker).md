# **Предисловие** 
Установить docker, docker-machine и virtualbox. 
Docker и docker-machine могут быть установлены с использованием [системы управления пакетами Brew](https://ru.wikipedia.org/wiki/Homebrew_(менеджер_пакетов_в_Mac_OS)), а [VirtualBox](https://ru.wikipedia.org/wiki/VirtualBox)  с использованием Managed Software Center.

#### Проверка
Проверить версию докера можно с помощью следующей команды:
docker -v

# **Задания**

### 01. Создай виртуалку (виртуальную машину) используя docker-machine и VirtualBox драйвер и назвать её Char
[документация](https://docs.docker.com/machine/reference/create/)

#### Решение
docker-machine create --driver virtualbox Char

#### Объяснение
При создании виртуалки используется флаг --driver чтобы указать на каком провайдере (VirtualBox, DigitalOcean, AWS и т.д.) создать машину и аргумент (Char), указывающий имя созданной машины

#### Проверка
docker-machine [ls](https://docs.docker.com/machine/reference/ls/) — Команда ls пытается подключиться к каждому хосту параллельно.
Если данный хост не отвечает менее чем через 10 секунд, команда ls сообщает, что этот хост находится в состоянии тайм-аута.

### 02. Получи IP адрес виртуалки с именем Char
[документация](https://docs.docker.com/machine/reference/ip/)

#### Решение
docker-machine ip Char

#### Объяснение
Такая команда, прими как должное 

#### Проверка
Получить айпишники других машин ранее созданных, например
$ docker-machine ip dev
192.168.99.104

или 

$ docker-machine ip dev dev2
192.168.99.104
192.168.99.105

### 03. Определи переменные, необходимые для виртуальной машины Char, в общем окружении терминала, чтобы без ошибок запускать команду docker ps. Нужно исправить все четыре переменные среды с помощью одной команды, и не разрешается использовать встроенную в оболочку оболочку для установки этих переменных вручную.
[документация docker ps](https://docs.docker.com/engine/reference/commandline/ps/)
[документация docker machine env](https://docs.docker.com/machine/reference/env/)

#### Решение
eval $(docker-machine env Char)

#### Объяснение
Такая команда, прими как должное 

#### Проверка
Получить айпишники других машин ранее созданных, например

$ docker-machine ip dev
192.168.99.104
$ docker-machine ip dev dev2
192.168.99.104
192.168.99.105