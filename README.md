# Практическая работа № 4. Ansible

## Цель работы

Развернуть веб-сервер Nginx на второй виртуальной машине с помощью Ansible.

## Ход работы

1. Отключил запуск `weather.sh` в crontab.

   ![crontab](screenshots/01-cron.webp)

2. Склонировал виртуальную машину с генерацией новых MAC-адресов.

   ![Клонирование](screenshots/02-clone.webp)
   ![Виртуальные машины](screenshots/02-vms.webp)

3. Создал сеть NAT `10.0.2.0/24` и подключил к ней обе ВМ. Первая получила IP `10.0.2.15`, вторая `10.0.2.4`. Проверил связь командой `ping -c 4 10.0.2.4`. Потерь пакетов нет.

   ![Сеть NAT](screenshots/03-network.webp)
   ![Проверка сети](screenshots/04-ping.webp)

4. На второй ВМ настроил пользователя `runner` с правами sudo без пароля. С первой ВМ скопировал существующий SSH-ключ и подключился ко второй.

   ```bash
   ssh-copy-id runner@10.0.2.4
   ssh runner@10.0.2.4
   ```

   ![SSH](screenshots/05-ssh.webp)

5. На первой ВМ установил Ansible и создал каталог `lab-ansible`. В файле `inventory.ini` указал адрес второй ВМ и пользователя `runner`.

   ```bash
   sudo apt install ansible -y
   ansible all -i inventory.ini -m ping
   ```

   Получил ответ `pong`.

   ![Ansible ping](screenshots/06-ansible-ping.webp)

6. Создал `playbook.yml` для установки Nginx. Проверил синтаксис, выполнил тестовый и обычный запуск.

   ```bash
   ansible-playbook playbook.yml -i inventory.ini --syntax-check
   ansible-playbook playbook.yml -i inventory.ini --check --diff
   ansible-playbook playbook.yml -i inventory.ini
   curl -I http://10.0.2.4
   ```

   Nginx уже был установлен. Ansible завершил работу без ошибок (`changed=0`, `failed=0`). Сервер вернул `200 OK`.

   ![Синтаксис](screenshots/07-syntax.webp)
   ![Запуск](screenshots/08-deploy.webp)

7. Создал свой `index.html` и добавил в плейбук копирование файла в `/var/www/html/index.html` и запуск Nginx. Выполнил плейбук и открыл `http://10.0.2.4` в браузере первой ВМ.

   ![Сайт](screenshots/09-site.webp)

## Вывод

Научился подключаться к другой виртуальной машине через Ansible, писать простой плейбук и размещать веб-страницу на Nginx. Сайт доступен с первой ВМ.
