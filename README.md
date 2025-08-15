# ansible-openldap
# Основной сценарий:
- Установка openldap.
- Смена пароля админа.
- Установка домена и организации.
- Добавление 2 пользователей.
- Добавление двух групп.

# Реализация:
Реализована роль с задачами используя которые можно:
- Установить пакеты требуемые для openldap
- Установить пароль администратора, подразумеваеем под этим - {0}config, config dn: olcDatabase={0}config,cn=config). (прим. 1)
- Установить домен и организацию.
- Добавить пользователя.
- Добавить группу.

Также используя роль, создан плейбук (playbook.yml), который выполняет основной сценарий.


## Использование:

### Предварительная настройка:

Требуется таргет узел Ubuntu 22.04, будем использовать для этого docker контейнер, создадим простой Dockerfile, где настроим ssh.

```
sudo docker build -t ansible-img .
sudo docker run -d -p 2222:22 --name ansible-container ansible-img
```

Используя эти команды, создается контейнер доступный на локальном хосте для ssh(root:root)

Можно использовать следующие команды для настройки ssh:

```
ssh root@127.0.0.1 -p 2222 # подключение по ssh
```

в случае проблем с ssh, в т.ч. у Ansible.

```
ssh-keygen -f "${USER_PATH}/.ssh/known_hosts" -R "[127.0.0.1]:2222"
ssh-keyscan -p 2222 127.0.0.1 >> ~/.ssh/known_hosts
```

проверка Ansible на доступность

```
ansible all -m ping -i inventory.ini -v
```

![screenshot](docs/images/pongping.png)

### Запуск основного сценария:

Для начала зададим переменные в файле config.yml, они требуются для выполнения всех пунктов сценария.

Теперь выполним:

```
ansible-playbook -i inventory.ini playbook.yml
```

![screenshot](docs/images/playbook.png)

### Ручная валидация:

```
ssh root@127.0.0.1 -p 2222
```

используем следующее, указывая домен из конфига и пароль:

```
ldapsearch -x -H ldap://localhost -b "dc=test,dc=com" -D "cn=admin,dc=test,dc=com" -w password
```

![screenshot](docs/images/mainscenario.png)

проверим пароль главного администратора(прим.1):

```
ldapwhoami -x -H ldap://localhost -D "cn=admin,cn=config" -w root
```

![screenshot](docs/images/adminpasswd.png)

можно увидеть, что наш пароль установлен.

# Примечание:
1. Для {0}config, config dn: olcDatabase={0}config,cn=config) не удается установить пароль посредством community.general.ldap_passwd , в других случаях, например, смена пароля для администратора определенного домена, можно использовать этот вариант. https://docs.ansible.com/ansible/latest/collections/community/general/ldap_passwd_module.html
