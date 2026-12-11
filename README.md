# Лабораторная работа 5

Ansible advanced. Работа с переменными.

## Ход работы

Использовал те же две виртуалки что и в 4 лабе (10.0.2.15 и 10.0.2.4).

Создал каталог и проверил связь между машинами.

```bash
mkdir -p ~/lab-ansible5
cd ~/lab-ansible5
ping -c 3 10.0.2.4
ansible all -i '10.0.2.4,' -u runner -m ping
```

Получил pong.

В [inventory.ini](inventory.ini) указал вторую ВМ.

```ini
[scanners]
10.0.2.4 ansible_user=runner
```

В [targets.txt](targets.txt) записал адреса обеих виртуалок.

```text
10.0.2.15
10.0.2.4
```

```bash
ansible scanners -i inventory.ini -m ping
```

## Первый вариант

В [playbook.yml](playbook.yml) прописал установку nmap и копирование файла с адресами на вторую ВМ.

Для сканирования использовал nmap с параметрами -iL, -p 80 и -oG. Результат сохранил через register и вывел через debug.

```bash
ansible-playbook -i inventory.ini playbook.yml --syntax-check
ansible-playbook -i inventory.ini playbook.yml
```

Обе машины доступны, на обеих открыт 80 порт. Получил ok=5, changed=3, failed=0.

## Второй вариант

В [playbook_loop.yml](playbook_loop.yml) сделал сканирование через loop. Файл targets.txt читается через lookup на первой ВМ, адреса передаются по одному.

```bash
ansible-playbook -i inventory.ini playbook_loop.yml
```

Nmap уже установлен поэтому повторной установки не было. Результаты сканирования те же, ok=4, changed=1, failed=0.

## Вывод

Сделал два варианта плейбука для сканирования через nmap, поработал с register, debug и loop.
