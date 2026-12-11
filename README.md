# Лабораторная работа 4

Ansible basics. Деплой nginx.

## Ход работы

Отключил запуск weather.sh из прошлой лабы через crontab.

```bash
crontab -e
crontab -l
```

Склонировал виртуалку в VirtualBox с генерацией новых MAC-адресов. Создал сеть NAT 10.0.2.0/24 и подключил обе ВМ к ней.

```bash
ip -br a
ping -c 4 10.0.2.4
```

IP первой ВМ 10.0.2.15, второй 10.0.2.4. Пакеты доходят без потерь.

На второй ВМ уже был пользователь runner. Настроил ему sudo без пароля.

```bash
sudo usermod -aG sudo runner
sudo visudo -f /etc/sudoers.d/runner
```

```text
runner ALL=(ALL) NOPASSWD:ALL
```

С первой ВМ скопировал существующий SSH ключ на вторую.

```bash
ssh-copy-id runner@10.0.2.4
ssh runner@10.0.2.4
exit
```

Подключение работает без пароля.

На первой ВМ установил Ansible и создал каталог для лабы.

```bash
sudo apt update
sudo apt install ansible -y
mkdir -p ~/lab-ansible
cd ~/lab-ansible
```

В [inventory.ini](inventory.ini) указал вторую ВМ.

```ini
[webservers]
10.0.2.4 ansible_user=runner
```

```bash
ansible all -i inventory.ini -m ping
```

Получил pong.

Создал [playbook.yml](playbook.yml) с задачей установки nginx через apt.

```bash
ansible-playbook playbook.yml -i inventory.ini --syntax-check
ansible-playbook playbook.yml -i inventory.ini --check --diff
ansible-playbook playbook.yml -i inventory.ini
```

Nginx уже был установлен. Получил ok=2, changed=0, failed=0.

```bash
curl -I http://10.0.2.4
```

Сервер вернул 200 OK.

Создал [index.html](index.html) и дописал в плейбук копирование страницы в /var/www/html/index.html и запуск nginx.

```bash
ansible-playbook playbook.yml -i inventory.ini
curl http://10.0.2.4
```

Открыл http://10.0.2.4 в Firefox на первой ВМ. Отображается моя страница.

## Вывод

Настроил управление второй ВМ через Ansible и развернул свою страницу на nginx.
