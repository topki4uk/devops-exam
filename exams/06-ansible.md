# 6. Ansible и управление конфигурацией

Вопросы 1–8. Сквозная тема раздела: идемпотентность и понимание того, что
реально произошло на хостах.

---

### 1. Что содержит inventory и откуда Ansible берёт хосты

**Коротко.** Inventory — список управляемых хостов и групп плюс переменные
подключения. Ansible берёт его из файла, указанного через `-i`, из
`ansible.cfg` (`inventory = ...`) или из `/etc/ansible/hosts` по умолчанию;
для облаков используют dynamic inventory-плагин.

**Как работает.**
- Форматы: INI, YAML, JSON. Группы могут быть вложенными (`[children]`),
  переменные — в `group_vars/` и `host_vars/`.
- Типовые переменные: `ansible_host`, `ansible_user`, `ansible_port`,
  `ansible_ssh_private_key_file`, `ansible_connection` (`ssh`, `local`,
  `docker`).
- Dynamic inventory: плагин запрашивает API (например, `aws_ec2` или
  `gcp_compute`) и строит группы по тегам; результат можно кешировать.
- `all`, `ungrouped` и `localhost` — встроенные группы.

**Команды.**

```bash
ansible-inventory -i inventory.ini --list
ansible-inventory -i inventory.ini --graph
ansible all -i inventory.ini -m ping
```

**Граница.** Inventory — не вечный список серверов: в облаке он меняется,
поэтому динамический источник надёжнее ручного файла. И наличие хоста в
inventory не значит, что он доступен: это проверяет `ping` или `ssh`.

---

### 2. Как связаны play, task и module

**Коротко.** Playbook — список play. Play привязывает набор задач к группе
хостов и задаёт переменные и права. Task — одно действие, вызывающее модуль.
Module — код, который реально что-то делает на хосте.

**Как работает.**
- Playbook (YAML) → plays (`hosts`, `become`, `vars`, `roles`, `tasks`) →
  tasks (`name`, модуль с аргументами, `when`, `loop`, `register`).
- Модуль исполняется на целевом хосте (или локально) и возвращает JSON:
  `changed`, `failed`, `stdout`. По нему Ansible решает, менять ли состояние.
- Plays выполняются по порядку, tasks внутри play — тоже по порядку.
  Handlers запускаются в конце play или по `meta: flush_handlers`.
- Роли — способ упаковать tasks, handlers, vars и шаблоны.

**Пример.**

```yaml
- hosts: web
  become: true
  tasks:
    - name: install nginx
      ansible.builtin.apt:
        name: nginx
        state: present
```

**Граница.** Task не равен модулю: task — это вызов с параметрами и
условиями, один модуль может вызываться в разных task. Поле `name` влияет
только на читаемость вывода, но не на выполнение.

---

### 3. Что означает идемпотентность playbook

**Коротко.** Повторный прогон на неизменной машине не меняет систему и
показывает `changed=0`. Модуль сам проверяет текущее состояние — пакет
установлен, файл с таким содержимым, сервис запущен — и действует только при
расхождении.

**Как работает.**
- Декларативные модули (`apt`, `copy`, `template`, `service`, `user`)
  сравнивают желаемое с фактическим.
- `changed` — не ошибка, а «было изменение»; `ok` — уже в нужном состоянии.
- `--check` — прогон без изменений (поддерживается не всеми модулями),
  `--diff` — показать, что изменилось.
- У `command` и `shell` идемпотентности нет: они всегда `changed`, пока не
  заданы `changed_when`, `creates` или `removes`.
- Handlers срабатывают только при `changed`; на этом строится рестарт
  сервиса после изменения конфига.

**Пример.**

```yaml
- name: config
  ansible.builtin.template:
    src: app.conf.j2
    dest: /etc/app/app.conf
  notify: restart app
```

**Граница.** `changed=0` не доказывает, что система правильная: playbook мог
просто не покрывать нужное, а `changed_when: false` скрывает изменения.
Идемпотентность — свойство конкретной задачи, а не всего playbook.

---

### 4. Повторный прогон дал `changed=12`

**Коротко.** Смотрю, какие именно задачи `changed`: запускаю с
`--check --diff` и `-v` и ищу задачи, которые всегда считают себя
изменившимися. Чаще всего это `command`/`shell` без `changed_when`, шаблоны с
меняющимся содержимым, рестарты и `lineinfile`.

**Порядок проверки.**
1. `ansible-playbook site.yml --check --diff -v` — список задач и diff; в
   check mode часть модулей ведёт себя иначе, это надо учитывать.
2. Сузить область: `--start-at-task`, `--tags`, `--limit`.
3. Типовые причины:
   - `command`/`shell` без `changed_when: false` или `creates: /path`;
   - `template`/`copy` с `timestamp`, `date` или случайным значением;
   - `lineinfile`/`blockinfile` с нестабильным regexp или маркерами;
   - `service` с `state: restarted` вместо `started`;
   - `apt`/`yum` с `state: latest` — обновляет при каждом прогоне;
   - `file` с `state: touch` — меняет mtime;
   - handlers, которые дергаются от таких задач;
   - `git`/`get_url` без фиксации версии.
4. Исправить: `changed_when`, `creates`, `state: present/started`,
   зафиксировать версии, убрать динамику из шаблонов.

**Граница.** `changed=12` не обязательно баг: первый прогон на новой машине
законно меняет 12 задач. Сравнивать нужно два прогона подряд на одной и той
же машине. Check mode не гарантирует, что изменений не будет.

---

### 5. Нужна команда с пайпом и редиректом: `shell` или `command`

**Коротко.** Если нужен пайп, редирект, glob или подстановка переменных —
`shell`: он запускает команду через `/bin/sh -c`. Если нужна просто команда
без шелла — `command`: он безопаснее и предсказуемее, но пайпы не понимает.

**Как работает.**
- `command` не вызывает shell: `|`, `>`, `&&`, `$VAR`, `*` остаются
  аргументами команды.
- `shell` вызывает `/bin/sh -c "..."`; для bash-синтаксиса указывают
  `executable: /bin/bash`.
- Оба модуля не идемпотентны: добавляйте `creates`, `removes`,
  `changed_when`.
- Вывод читают через `register` и `stdout`, а не парсингом в шелле, если
  есть подходящий модуль.

**Пример.**

```yaml
- name: count errors
  ansible.builtin.shell: grep -c ERROR /var/log/app.log || true
  register: errs
  changed_when: false
```

Если задачу решает специализированный модуль (`find`, `slurp`,
`lineinfile`), лучше он: он идемпотентен и возвращает структурированный
результат.

**Граница.** `shell` с пользовательскими данными — риск инъекции: не
подставляйте `{{ user_input }}` в строку без экранирования. И `shell` не
всегда правильный выбор: пайп часто заменяется модулем.

---

### 6. Playbook упал на третьей задаче из восьми

**Коротко.** На упавшем хосте выполнены задачи 1–2, задачи 3–8 не
выполнялись. Остальные хосты продолжают по стратегии: по умолчанию `linear`
ждёт все хосты на каждом шаге, но падение одного не останавливает других,
если не включён `any_errors_fatal`. Состояние частичное, поэтому повторный
запуск должен быть идемпотентным.

**Как работает.**
- `linear` — задачи идут по всем хостам шаг за шагом; упавший хост
  выпадает, остальные продолжают.
- `free` — каждый хост идёт своим темпом.
- `serial` — выполнение батчами; `max_fail_percentage` задаёт порог.
- `ignore_errors: true` помечает задачу failed, но позволяет play
  продолжаться; `failed_when` и `changed_when` меняют трактовку результата.
- `block`/`rescue`/`always` — обработка ошибок и уборка.

**Что делать.**
1. Прочитать вывод: задача, модуль, `msg`, `stderr`.
2. Проверить хост вручную: SSH, логи, состояние сервиса.
3. Исправить причину и повторить с `--limit <host>` и
   `--start-at-task="..."` либо прогнать весь playbook — идемпотентные задачи
   1–2 не навредят.
4. Для отладки: `--step` (подтверждение каждой задачи), `-vvv`.
5. Повторить только упавшие хосты можно через retry-файл:
   `--limit @site.retry`.

**Граница.** «Упало на третьей» не значит «сломало только третью»: первые две
уже могли изменить систему. И `--start-at-task` не выполняет handlers и
зависимости — иногда надёжнее прогнать всё.

---

### 7. Ansible Vault: что защищает и чего не защищает

**Коротко.** Vault шифрует файлы и строки с секретами в репозитории (AES256,
пароль или ключ), чтобы они не лежали открытым текстом. Он не защищает
секреты на целевой машине, в логах и в памяти и не управляет доступом и
ротацией.

**Что защищает.**
- Файлы вроде `group_vars/vault.yml`, ключи и сертификаты — в зашифрованном
  виде в Git.
- Отдельные значения: `ansible-vault encrypt_string`.
- Расшифровка происходит только при запуске, с
  `--vault-password-file` или `--ask-vault-pass`.

**Чего не защищает.**
- Секреты после расшифровки на хосте, во временных файлах, в fact-кеше и в
  логах; для вывода нужен `no_log: true`.
- Пароль vault: если он лежит рядом в репозитории, смысла в шифровании нет;
  его хранят в CI-секрете или менеджере секретов.
- Разграничение доступа: кто может запустить playbook, тот получит секреты.
- Ротацию и аудит — Vault их не делает.

**Команды.**

```bash
ansible-vault encrypt secrets.yml
ansible-vault edit secrets.yml
ansible-vault view secrets.yml
ansible-playbook site.yml --ask-vault-pass
```

**Граница.** Шифрование в Git не спасает от утечки через логи и `-vvv`;
`no_log` скрывает вывод, но не все модули и не `debug`. Один общий пароль
vault на всю команду — тоже риск.

---

### 8. Роль или один большой playbook

**Коротко.** На ревью я бы предложил роли, если части переиспользуются или их
несколько; один playbook — для маленькой задачи. Роль даёт структуру
(tasks/handlers/defaults/vars/templates/meta), параметры и тестируемость;
большой файл — только линейный сценарий.

**Как работает.**
- Роль: `defaults/main.yml` (легко переопределить), `vars/main.yml`
  (приоритетнее), `tasks/main.yml`, `handlers`, `templates`, `files`,
  `meta` (зависимости); для тестов — molecule.
- Подключение: `roles:` в play или `include_role`/`import_role`; параметры
  передаются переменными.
- Плюсы: переиспользование между проектами, понятные границы, тесты, ревью
  по частям.
- Минусы: больше файлов и церемоний; для одноразового скрипта это
  оверинжиниринг.

**Что сказать.** «Разделил бы по ответственности: роль на nginx, роль на
приложение, playbook — оркестрация. Если это один сервис на один хост, можно
и один playbook, но с выделенными task-файлами».

**Граница.** Роль не делает playbook идемпотентным автоматически — это
свойство задач. И «всё в роли» без параметров превращается в копипасту с
другим именем.

---

## Источники

- Ansible Documentation: https://docs.ansible.com/ansible/latest/
- Inventory: https://docs.ansible.com/ansible/latest/inventory_guide/intro_inventory.html
- Playbooks: https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_intro.html
- Roles: https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_reuse_roles.html
- Check mode: https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_checkmode.html
- Error handling: https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_error_handling.html
- Vault: https://docs.ansible.com/ansible/latest/vault_guide/index.html
- `shell` module: https://docs.ansible.com/ansible/latest/collections/ansible/builtin/shell_module.html
- `command` module: https://docs.ansible.com/ansible/latest/collections/ansible/builtin/command_module.html
