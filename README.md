# Домашнее задание к занятию 3 "`Тестирование roles`" - `Белов Михаил`

## Подготовка к выполнению

1. Установите molecule и его драйвера: `pip3 install molecule molecule_docker molecule_podman`.
2. Выполните `docker pull aragast/netology:latest` — это образ с podman, tox и несколькими пайтонами (3.7 и 3.9) внутри.


## Основная часть
Ваша цель — настроить тестирование ваших ролей.

Задача — сделать сценарии тестирования для vector.

Ожидаемый результат — все сценарии успешно проходят тестирование ролей.

### Molecule

1. Запустите `molecule test -s ubuntu_xenial` (или с любым другим сценарием, не имеет значения) внутри корневой директории clickhouse-role, посмотрите на вывод команды. Данная команда может отработать с ошибками или не отработать вовсе, это нормально. Наша цель - посмотреть как другие в реальном мире используют молекулу И из чего может состоять сценарий тестирования.

`Роль clickhouse-role устарела и современный molecule не работает с синтаксисом данной роли. Пришлось менять файл molecule.yml для запуска тестирования. Куча ошибок. Мало информативно:`
![Clickhouse testing](/img/clickhouse_testing.png)

2. Перейдите в каталог с ролью vector-role и создайте сценарий тестирования по умолчанию при помощи `molecule init scenario --driver-name docker`.

`Команда в задании устарела. Актуальная команда:`
```
molecule init scenario
```

3. Добавьте несколько разных дистрибутивов (oraclelinux:8, ubuntu:latest) для инстансов и протестируйте роль, исправьте найденные ошибки, если они есть.

`Добавил в molecule.yml дистрибутивы:`
```
platforms:
  - name: centos-8
    image: geerlingguy/docker-centos8-ansible:latest
    pre_build_image: true
    privileged: true
    volumes:
      - /sys/fs/cgroup:/sys/fs/cgroup:rw
    command: /usr/sbin/init
    groups:
      - rhel_family

  - name: ubuntu-22-04
    image: geerlingguy/docker-ubuntu2204-ansible:latest
    pre_build_image: true
    privileged: true
    volumes:
      - /sys/fs/cgroup:/sys/fs/cgroup:rw
    command: /lib/systemd/systemd
    groups:
      - debian_family

  - name: ubuntu-20-04
    image: geerlingguy/docker-ubuntu2004-ansible:latest
    pre_build_image: true
    privileged: true
    volumes:
      - /sys/fs/cgroup:/sys/fs/cgroup:rw
    command: /lib/systemd/systemd
    groups:
      - debian_family
```
`Добавил линтеры:`
```
lint: |
  ansible-lint .
  yamllint .
```
`Скачал линтеры:`
```
pip3 install ansible-lint yamllint
```
`Запуск полного тестирования роли:`
```
molecule test
```
![Molecule test](/img/molecule_test.png)

`Исправил файл meta/main.yml`
`Изменил имя директории роли с vector-role на vector_role`
`Исправил файлы create.yml и destroy.yml`
`Все этапы тестирования прошли успешно`

4. Добавьте несколько assert в verify.yml-файл для проверки работоспособности vector-role (проверка, что конфиг валидный, проверка успешности запуска и др.).
5. Запустите тестирование роли повторно и проверьте, что оно прошло успешно.

`Asserts added. Результаты выполнения molecul verify:`
```
PLAY [Verify] ******************************************************************

TASK [Gathering Facts] *********************************************************
ok: [ubuntu-22-04]
ok: [centos-8]
ok: [ubuntu-20-04]

TASK [Check if Vector is installed] ********************************************
ok: [ubuntu-20-04]
ok: [ubuntu-22-04]
ok: [centos-8]

TASK [Display Vector version] **************************************************
ok: [centos-8] => {
    "msg": "Vector version: vector 0.53.0 (x86_64-unknown-linux-gnu 2b51b40 2026-01-27 21:46:39.386326724)"
}
ok: [ubuntu-20-04] => {
    "msg": "Vector version: vector 0.53.0 (x86_64-unknown-linux-gnu 2b51b40 2026-01-27 21:46:39.386326724)"
}
ok: [ubuntu-22-04] => {
    "msg": "Vector version: vector 0.53.0 (x86_64-unknown-linux-gnu 2b51b40 2026-01-27 21:46:39.386326724)"
}

TASK [Assert Vector is installed] **********************************************
ok: [centos-8] => {
    "changed": false,
    "msg": "Vector is installed successfully"
}
ok: [ubuntu-20-04] => {
    "changed": false,
    "msg": "Vector is installed successfully"
}
ok: [ubuntu-22-04] => {
    "changed": false,
    "msg": "Vector is installed successfully"
}

TASK [Check if Vector config file exists] **************************************
ok: [ubuntu-20-04]
ok: [ubuntu-22-04]
ok: [centos-8]

TASK [Assert Vector config exists] *********************************************
ok: [centos-8] => {
    "changed": false,
    "msg": "Vector config file exists"
}
ok: [ubuntu-20-04] => {
    "changed": false,
    "msg": "Vector config file exists"
}
ok: [ubuntu-22-04] => {
    "changed": false,
    "msg": "Vector config file exists"
}

TASK [Validate Vector configuration] *******************************************
ok: [ubuntu-20-04]
ok: [centos-8]
ok: [ubuntu-22-04]

TASK [Assert Vector configuration is valid] ************************************
ok: [centos-8] => {
    "changed": false,
    "msg": "Vector configuration is valid"
}
ok: [ubuntu-20-04] => {
    "changed": false,
    "msg": "Vector configuration is valid"
}
ok: [ubuntu-22-04] => {
    "changed": false,
    "msg": "Vector configuration is valid"
}

TASK [Check Vector service status] *********************************************
ok: [ubuntu-22-04]
ok: [ubuntu-20-04]
ok: [centos-8]

TASK [Display service status] **************************************************
ok: [centos-8] => {
    "msg": [
        "Service active: active",
        "Service substate: running",
        "Service restarts: 0"
    ]
}
ok: [ubuntu-20-04] => {
    "msg": [
        "Service active: active",
        "Service substate: running",
        "Service restarts: 0"
    ]
}
ok: [ubuntu-22-04] => {
    "msg": [
        "Service active: active",
        "Service substate: running",
        "Service restarts: 0"
    ]
}

TASK [Assert Vector service is running] ****************************************
ok: [centos-8] => {
    "changed": false,
    "msg": "Vector service is running successfully"
}
ok: [ubuntu-20-04] => {
    "changed": false,
    "msg": "Vector service is running successfully"
}
ok: [ubuntu-22-04] => {
    "changed": false,
    "msg": "Vector service is running successfully"
}

TASK [Check Vector logs for successful start] **********************************
ok: [ubuntu-20-04]
ok: [centos-8]
ok: [ubuntu-22-04]

TASK [Display recent Vector logs] **********************************************
ok: [centos-8] => {
    "msg": [
        "-- Logs begin at Tue 2026-03-17 15:04:00 UTC, end at Tue 2026-03-17 15:17:44 UTC. --",
        "Mar 17 15:07:57 centos-8 systemd[1]: Started Vector Service.",
        "Mar 17 15:07:57 centos-8 vector[455]: 2026-03-17T15:07:57.678925Z  INFO vector::app: Log level is enabled. level=\"info\"",
        "Mar 17 15:07:57 centos-8 vector[455]: 2026-03-17T15:07:57.680095Z  INFO vector::app: Loading configs. paths=[\"/etc/vector/vector.yml\"]",
        "Mar 17 15:07:57 centos-8 vector[455]: 2026-03-17T15:07:57.707725Z  INFO vector::topology::running: Running healthchecks.",
        "Mar 17 15:07:57 centos-8 vector[455]: 2026-03-17T15:07:57.707817Z  INFO vector: Vector has started. debug=\"false\" version=\"0.53.0\" arch=\"x86_64\" revision=\"2b51b40 2026-01-27 21:46:39.386326724\"",
        "Mar 17 15:07:57 centos-8 vector[455]: 2026-03-17T15:07:57.707825Z  INFO vector::app: API is disabled, enable by setting `api.enabled` to `true` and use commands like `vector top`.",
        "Mar 17 15:07:57 centos-8 vector[455]: 2026-03-17T15:07:57.707884Z  INFO vector::topology::builder: Healthcheck disabled.",
        "Mar 17 15:07:57 centos-8 vector[455]: 2026-03-17T15:07:57.707972Z  INFO source{component_kind=\"source\" component_id=sample_file component_type=file}: vector::sources::file: Starting file server. include=[\"/home/mike/logs/*.log\"] exclude=[]"
    ]
}
ok: [ubuntu-20-04] => {
    "msg": [
        "-- Logs begin at Tue 2026-03-17 15:04:02 UTC, end at Tue 2026-03-17 15:17:44 UTC. --",
        "Mar 17 15:07:57 ubuntu-20-04 systemd[1]: Started Vector Service.",
        "Mar 17 15:07:57 ubuntu-20-04 vector[760]: 2026-03-17T15:07:57.728019Z  INFO vector::app: Log level is enabled. level=\"info\"",
        "Mar 17 15:07:57 ubuntu-20-04 vector[760]: 2026-03-17T15:07:57.729567Z  INFO vector::app: Loading configs. paths=[\"/etc/vector/vector.yml\"]",
        "Mar 17 15:07:57 ubuntu-20-04 vector[760]: 2026-03-17T15:07:57.760607Z  INFO vector::topology::running: Running healthchecks.",
        "Mar 17 15:07:57 ubuntu-20-04 vector[760]: 2026-03-17T15:07:57.760714Z  INFO vector: Vector has started. debug=\"false\" version=\"0.53.0\" arch=\"x86_64\" revision=\"2b51b40 2026-01-27 21:46:39.386326724\"",
        "Mar 17 15:07:57 ubuntu-20-04 vector[760]: 2026-03-17T15:07:57.760724Z  INFO vector::app: API is disabled, enable by setting `api.enabled` to `true` and use commands like `vector top`.",
        "Mar 17 15:07:57 ubuntu-20-04 vector[760]: 2026-03-17T15:07:57.760783Z  INFO vector::topology::builder: Healthcheck disabled.",
        "Mar 17 15:07:57 ubuntu-20-04 vector[760]: 2026-03-17T15:07:57.760895Z  INFO source{component_kind=\"source\" component_id=sample_file component_type=file}: vector::sources::file: Starting file server. include=[\"/home/mike/logs/*.log\"] exclude=[]"
    ]
}
ok: [ubuntu-22-04] => {
    "msg": [
        "Mar 17 15:07:57 ubuntu-22-04 systemd[1]: Started Vector Service.",
        "Mar 17 15:07:57 ubuntu-22-04 vector[734]: 2026-03-17T15:07:57.741970Z  INFO vector::app: Log level is enabled. level=\"info\"",
        "Mar 17 15:07:57 ubuntu-22-04 vector[734]: 2026-03-17T15:07:57.743556Z  INFO vector::app: Loading configs. paths=[\"/etc/vector/vector.yml\"]",
        "Mar 17 15:07:57 ubuntu-22-04 vector[734]: 2026-03-17T15:07:57.772290Z  INFO vector::topology::running: Running healthchecks.",
        "Mar 17 15:07:57 ubuntu-22-04 vector[734]: 2026-03-17T15:07:57.772380Z  INFO vector: Vector has started. debug=\"false\" version=\"0.53.0\" arch=\"x86_64\" revision=\"2b51b40 2026-01-27 21:46:39.386326724\"",
        "Mar 17 15:07:57 ubuntu-22-04 vector[734]: 2026-03-17T15:07:57.772389Z  INFO vector::app: API is disabled, enable by setting `api.enabled` to `true` and use commands like `vector top`.",
        "Mar 17 15:07:57 ubuntu-22-04 vector[734]: 2026-03-17T15:07:57.772508Z  INFO vector::topology::builder: Healthcheck disabled.",
        "Mar 17 15:07:57 ubuntu-22-04 vector[734]: 2026-03-17T15:07:57.772681Z  INFO source{component_kind=\"source\" component_id=sample_file component_type=file}: vector::sources::file: Starting file server. include=[\"/home/mike/logs/*.log\"] exclude=[]"
    ]
}

TASK [Verify Vector started successfully] **************************************
ok: [centos-8] => {
    "changed": false,
    "msg": "Vector started successfully with healthcheck disabled"
}
ok: [ubuntu-20-04] => {
    "changed": false,
    "msg": "Vector started successfully with healthcheck disabled"
}
ok: [ubuntu-22-04] => {
    "changed": false,
    "msg": "Vector started successfully with healthcheck disabled"
}

PLAY RECAP *********************************************************************
centos-8                   : ok=14   changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
ubuntu-20-04               : ok=14   changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
ubuntu-22-04               : ok=14   changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0

INFO     default ➜ verify: Executed: Successful
INFO     Molecule executed 1 scenario (1 successful)
```
6. Добавьте новый тег на коммит с рабочим сценарием в соответствии с семантическим версионированием.
```
git add .
git commit -m "Added and changed files for molecule"
git push
git tag -a v1.1 027acae -m "Версия 1.1: Добавлены файлы molecule"
git push origin v1.1
```
[Ссылка на репозиторий с ролью v1.1](https://github.com/bmw81/vector-role/tree/v1.1)

### Tox

1. Добавьте в директорию с vector-role файлы из [директории](https://github.com/netology-code/mnt-homeworks/blob/MNT-video/08-ansible-05-testing/example).
2. Запустите docker run --privileged=True -v <path_to_repo>:/opt/vector-role -w /opt/vector-role -it aragast/netology:latest /bin/bash, где path_to_repo — путь до корня репозитория с vector-role на вашей файловой системе.

![Docker run](/img/docker_run.png)

3. Внутри контейнера выполните команду tox, посмотрите на вывод.

![Tox](image.png)

4. Создайте облегчённый сценарий для molecule с драйвером molecule_podman. Проверьте его на исполнимость.
`Проверка синтаксиса:`

```
molecule test -s podman_minimal
```
![Podman tast](/img/podman_test.png)

5. Пропишите правильную команду в tox.ini, чтобы запускался облегчённый сценарий.
```
commands =
    {posargs:molecule test -s podman_minimal}
```
6. Запустите команду tox. Убедитесь, что всё отработало успешно.
7. Добавьте новый тег на коммит с рабочим сценарием в соответствии с семантическим версионированием.

[Ссылка на репозиторий версии 1.2](https://github.com/bmw81/vector-role/tree/v1.2)

После выполнения у вас должно получится два сценария molecule и один tox.ini файл в репозитории. Не забудьте указать в ответе теги решений Tox и Molecule заданий. В качестве решения пришлите ссылку на ваш репозиторий и скриншоты этапов выполнения задания.

