# **Предисловие** 
Установить docker, docker-machine и virtualbox. 
Docker и docker-machine могут быть установлены с использованием [системы управления пакетами Brew](https://ru.wikipedia.org/wiki/Homebrew_(менеджер_пакетов_в_Mac_OS)), а [VirtualBox](https://ru.wikipedia.org/wiki/VirtualBox)  с использованием Managed Software Center.

#### Проверка
Проверить версию докера можно с помощью следующей команды:

docker -v

***

***

# **Задания**

### 01. Создай виртуалку (виртуальную машину) используя docker-machine и VirtualBox драйвер и назвать её Char.
[документация docker-machine create](https://docs.docker.com/machine/reference/create/)

#### Решение
docker-machine create --driver virtualbox Char

#### Объяснение
При создании виртуалки используется флаг --driver чтобы указать на каком провайдере (VirtualBox, DigitalOcean, AWS и т.д.) создать машину и аргумент (Char), указывающий имя созданной машины

#### Проверка
docker-machine [ls](https://docs.docker.com/machine/reference/ls/) — Команда ls пытается подключиться к каждому хосту параллельно.
Если данный хост не отвечает менее чем через 10 секунд, команда ls сообщает, что этот хост находится в состоянии тайм-аута.

***

***

### 02. Получи IP адрес виртуалки с именем Char.
[документация docker-machine ip](https://docs.docker.com/machine/reference/ip/)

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

***

***

### 03. Определи переменные, необходимые для виртуальной машины Char, в общем окружении терминала, чтобы без ошибок запускать команду docker ps. Нужно исправить все четыре переменные среды с помощью одной команды, и не разрешается использовать встроенную в оболочку оболочку для установки этих переменных вручную.
[документация docker ps](https://docs.docker.com/engine/reference/commandline/ps/)

[документация docker machine env](https://docs.docker.com/machine/reference/env/)

#### Решение
eval $(docker-machine env Char)

#### Объяснение
При использовании команды docker-machine env Char можно наблюдать следующий вывод

export DOCKER_TLS_VERIFY="1"

export DOCKER_HOST="tcp://192.168.99.100:2376"

export DOCKER_CERT_PATH="/Users/vbrazhni/.docker/machine/machines/Char"

export DOCKER_MACHINE_NAME="Char"

Run this command to configure your shell: 

eval $(docker-machine env Char)

#### Проверка
docker-machine -ls вывод:

PHOTO NEEDED

Now the ACTIVE column of Char has * instead of -.

***

***

### 04. Получи (склонируй) контейнер hello-world из Docker Hub, где он доступен.

[документация docker pull](https://docs.docker.com/engine/reference/commandline/pull/)


#### Решение
docker pull hello-world

#### Объяснение


#### Проверка

***

***

### 05. Запусти контейнер hello-world и убедись, что он печатает приветственное сообщение.

[документация docker run](https://docs.docker.com/engine/reference/commandline/run/)

#### Решение
docker run hello-world

#### Объяснение
Такова команда, сынок, ничего не поделать

#### Проверка
Запустить другие контейнеры, предварительно их стянув pull-ом.

***

***

### 06. Запусти контейнер nginx, доступный в Docker Hub, в качестве фоновой задачи. Он должен называться overlord, иметь возможность перезапускаться самостоятельно, а его порт 80 должен быть подключен к порту 5000 Char. Можешь проверить правильность контейнера, нажав [сюда](http://<ip-de-char>:5000) или написав вручную http://<ip-de-char>:5000 в своем веб-браузере.

[документация docker run](https://docs.docker.com/engine/reference/commandline/run/)

#### Решение
docker run -d -p 5000:80 --name overlord --restart=always nginx


#### Объяснение
docker run --help:

-d, --detach — запускает контейнер в фоновом режиме и печатает ID контейнера.

--name string — даёт имя контейнера.

-p, --publish list — публикует порт(ы) контейнера на хосте.


#### Проверка

***

***

### 07. Получи внутренний IP-адрес контейнера overlord без запуска его оболочки и в одну команду.

[документация docker inspect](https://docs.docker.com/engine/reference/commandline/inspect/)


#### Решение

docker inspect -f '{{.NetworkSettings.IPAddress}}' overlord

#### Объяснение
Также можно отключить docker по умолчанию, чтобы проверить вывод команды docker, чтобы получить только значение IP-адреса:

docker inspect -f '{{ .NetworkSettings.IPAddress }}' e350390fd549
172.17.0.2
docker inspect --help:

-f, --format string — форматирует вывод, используя данный шаблон.

#### Проверка

***

***

### 08. Запусти оболочку из контейнера alpine и убедись, что можешь напрямую взаимодействовать с контейнером через свой терминал, и что контейнер удаляется после завершения выполнения оболочки.

[документация docker run](https://docs.docker.com/engine/reference/commandline/run/)

#### Решение
docker run -it --rm alpine /bin/sh

#### Объяснение
-i, --interactive — оставляет STDIN ([стандартный поток ввода](https://ru.wikipedia.org/wiki/Стандартные_потоки))открытым.

-t, --tty — размещает(включает) pseudo-tty (Устройство которое имеет функции физического терминала, фактически не являясь им).

--rm — автоматически удаляет контейнер при выходе.

#### Проверка

***

***

### 09. Из оболочки контейнера debian установи через диспетчер пакетов контейнера все, что нужно для компиляции исходного кода C и помести его в репозиторий git (конечно, перед этим убедись, что диспетчер пакетов и сами пакеты, уже находящиеся в контейнере, обновлены) . В этом упражнении следует указать только команды, которые будут запускаться непосредственно в контейнере.

[документация docker run](https://docs.docker.com/engine/reference/commandline/run/)

#### Решение
запусти контейнер командой
docker run -ti --rm debian

На упражнение ответом являются следующие команды

apt-get update

apt-get upgrade -y

apt-get install -y build-essential git


***

***

### 10. Создайте том под названием hatchery (инкубаторий).

[документация docker volume create](https://docs.docker.com/engine/reference/commandline/volume_create/)

#### Решение
docker volume create --name hatchery

#### Объяснение
--name - присваивает имя

#### Проверка
эту команду делай [docker volume ls](https://docs.docker.com/engine/reference/commandline/volume_ls/) пару раз в день и ничего болеть не будет

***

***

### 11. Перечисли все тома Docker, созданные на машине. Внимание. ТОМА (и ничего другого, понял да????).

[документация docker volume ls](https://docs.docker.com/engine/reference/commandline/volume_ls/)

#### Решение
docker volume ls

#### Объяснение
ls вместо тысячи слов


***

***

### 12. Запусти контейнер mysql в качестве фоновой задачи. Он должен иметь возможность перезапускаться самостоятельно в случае ошибки, а пароль root базы данных должен быть Kerrigan. Также убедись, что база данных хранится в томе hatchery (инкубаторий), что контейнер напрямую создает базу данных с именем zerglings, а сам контейнер называется spawning-pool.

[документация MySql Docker](https://hub.docker.com/_/mysql/)

#### Решение
docker run -d --name spawning-pool --restart=on-failure:10 -e MYSQL_ROOT_PASSWORD=Kerrigan -e MYSQL_DATABASE=zerglings -v hatchery:/var/lib/mysql mysql --default-authentication-plugin=mysql_native_password

или

docker run -d --name spawning-pool --restart=on-failure:10 -e MYSQL_ROOT_PASSWORD=Kerrigan -e MYSQL_DATABASE=zerglings -v hatchery:/var/lib/mysql mysql:5.7

#### Объяснение
docker run --help:

-e, --env list — обозначает переменные среды.

/var/lib/mysql - директория по умолчанию, где MySql контейнер пишет свои файлы

MYSQL_ROOT_PASSWORD - переменная обязательная и обозначает пароль, который будет установлен в качестве пароля для MySQL аккаунта корня суперпользователя.

MYSQL_DATABASE - эта переменная не является обязательной и позволяет указать имя базы данных, которая будет создана при запуске образа. Если был указан пользователь / пароль, то этому пользователю будет предоставлен доступ суперпользователя (соответствующий GRANT ALL) к этой базе данных.

#### Проверка

***

***

### 13. Распечатай переменные среды контейнера spawning-pool одной командой, чтобы убедиться, что правильно настроил свой контейнер.

[документация docker inspect](https://docs.docker.com/engine/reference/commandline/inspect/)

#### Решение
docker inspect -f '{{.Config.Env}}' spawning-pool

#### Объяснение

inspect - выводит низкоуровневую информацию по объектам

--format , -f - форматирует строку 

***

***

### 14. Запусти контейнер wordpress в качестве фоновой задачи, просто для удовольствия. Контейнер должен называться lair, его порт 80 должен быть привязан к порту 8080 виртуальной машины, и он должен иметь возможность использовать контейнер spawning-pool в качестве службы базы данных. Можешь попытаться получить доступ к lair на своей машине через веб-браузер, указав IP-адрес виртуальной машины в качестве URL-адреса. Поздравляю, ты только что развернул сайт на Wordpress двумя командами!

[документация docker run](https://docs.docker.com/engine/reference/commandline/run/)

[документация docker --link](https://docs.docker.com/network/links/)

#### Решение
docker run -d --name lair -p 8080:80 --link spawning-pool:mysql wordpress

#### Объяснение
Ссылки позволяют контейнерам обнаруживать друг друга и безопасно передавать информацию об одном контейнере в другой контейнер. Когда ты устанавливаешь ссылку, ты создаешь канал между исходным контейнером и получателем. После этого получатель может получить доступ к избранным данным об источнике. Чтобы создать ссылку, используется флаг --link.

***

***

### 15. Запусти контейнер phpmyadmin в качестве фоновой задачи. Он должен называться roach-warden, его порт 80 должен быть привязан к порту 8081 виртуальной машины, и он должен иметь возможность работать с базой данных, хранящейся в контейнере spawning-pool.

[документация docker phpmyadmin & MySQL server](https://omarghader.github.io/docker-tutorial-phpmyadmin-and-mysql-server/)

[документация docker run](https://docs.docker.com/engine/reference/commandline/run/)

[документация docker --link](https://docs.docker.com/network/links/)

#### Решение
docker run --name roach-warden  -d --link spawning-pool:db -p 8081:80 phpmyadmin/phpmyadmin


#### Объяснение

Phpmyadmin должен указывать на сервер MySQL. Надо связать оба контейнера, добавив параметр: --link name-of-container: name-of-imag.

***

***

### 16. Просмотри журналы контейнера spawning-pool в реальном времени, не запуская его оболочку.

[документация docker logs](https://docs.docker.com/engine/reference/commandline/logs/)

#### Решение
docker logs -f spawning-pool

#### Объяснение

журналы докеров -f <КОНТЕЙНЕР>

Параметры -f или --follow покажут вывод журнала в реальном времени.


***

***

### 17. Покажи все активные в данный момент контейнеры на виртуальной машине Char

[документация docker ps](https://docs.docker.com/engine/reference/commandline/ps/)

#### Решение
docker ps

#### Объяснение


#### Проверка

***

***

### 18. 

[документация ]()

[документация ]()

#### Решение


#### Объяснение


#### Проверка

***

***

### 19. 

[документация ]()

[документация ]()

#### Решение


#### Объяснение


#### Проверка

***

***

### 20. 

[документация ]()

[документация ]()

#### Решение


#### Объяснение


#### Проверка

***

***

### 21. 

[документация ]()

[документация ]()

#### Решение


#### Объяснение


#### Проверка

***

***

### 22. 

[документация ]()

[документация ]()

#### Решение


#### Объяснение


#### Проверка

***

***

### 23. 

[документация ]()

[документация ]()

#### Решение


#### Объяснение


#### Проверка

***

***

### 24. 

[документация ]()

[документация ]()

#### Решение


#### Объяснение


#### Проверка

***

***

### 25. 

[документация ]()

[документация ]()

#### Решение


#### Объяснение


#### Проверка

***

***

### 26. 

[документация ]()

[документация ]()

#### Решение


#### Объяснение


#### Проверка

***

***

### 27. 

[документация ]()

[документация ]()

#### Решение


#### Объяснение


#### Проверка

***

***

### 28. 

[документация ]()

[документация ]()

#### Решение


#### Объяснение


#### Проверка

***

***

### 29. 

[документация ]()

[документация ]()

#### Решение


#### Объяснение


#### Проверка

***

***

### 30. 

[документация ]()

[документация ]()

#### Решение


#### Объяснение


#### Проверка

***

***

### 31. 

[документация ]()

[документация ]()

#### Решение


#### Объяснение


#### Проверка

***

***

### 32. Принудительно завершить работу и удалить все контейнеры (независимо от их статуса) одной командой.

[документация docker rm](https://docs.docker.com/engine/reference/commandline/rm/)

#### Решение
docker rm -f $(docker ps -a -q)

#### Объяснение


***

***

### 33. Удали все образы контейнеров, хранящиеся на виртуальной машине Char с помощью одной команды

[документация docker rmi](https://docs.docker.com/engine/reference/commandline/rmi/)

#### Решение
docker rmi $(docker images -a -q)

#### Объяснение
rmi — удаляет один или несколько образов.

### 34. Удали виртуалку Aiur без использования rm-rf. 

[документация docker-machine rm](https://docs.docker.com/machine/reference/rm/)

#### Решение
docker-machine rm -y Aiur

#### Объяснение

rm — удаляет машину.
docker-machine rm --help:

-y — автоматическое «да» для продолжения удаления без запроса дополнительного подтверждения пользователя.