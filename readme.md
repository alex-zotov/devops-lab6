## DevOps зима 2026
## Лаб-6(1): Ansible - roles

Любой плейбук можно превратить в роль, распределив секции плейбука по отдельным файлам
При использовании роли Ансибл будет автоматически импортировать main.yml из
каждого каталога в соответствующую секцию плейбука

### Деплой веб-сервера с помощью role Ansible

Структура роли  
![role_dirs](./pic/role_dirs.png)

Первая задача внутри роли – установить NGINX на хост  
(tasks/main.yml)  
![task1](./pic/task1.png)

Вторая задача - копируем conf nginx.  
(tasks/main.yml)  
notify - handler, который взводится для рестарта nginx  
Здесь опасность, если плейбук сломается ниже, то при повторном запуске handler уже не взведётся  
Поэтому второй вариант делать отдельной задачей перезагрузку nginx
![task2](./pic/task2.png)

Шаблон конфига виртуального сайта  
![conf](./pic/conf.png)

Шаблон стартовой странички виртуального сайта  
![index](./pic/index.png)

Задача создания дирикторий виртуальных сайтов и копирования стартовых страничек  
![homes](./pic/homes.png)

handler перезапуска nginx  
(handlers/main.yml)  
![hadler](./pic/handler.png)

Плейбук с ролью  
![playbook](./pic/playbook.png)

Запуск плейбука. --diff показывает сделанные подстановки  
(run_playbook.sh)  
![run_sh](./pic/run_sh.png)

Собираем, запускаем в detach режиме контейнеры
```
sudo docker compose up --build -d
```
![start-containers](./pic/start-conteiners.png)

Проверим соединение по ssh  
```
ssh root@localhost -p 2222 -i ~/.ssh/id_ed25519
```
![ssh-test](./pic/ssh-test.png)

После запуска плейбука, проверим странички виртуальных сайтов
```
curl localhost:2282 -H 'Host: fizfak.com'
```
![fizfak](./pic/curl-fizfak.png)

```
curl localhost:2283 -H 'Host: mehmat.ru'
```
![fizfak](./pic/curl-mehmat.png)

