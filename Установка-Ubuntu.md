### Ubuntu

- Скачиваем docker-compose 

    `sudo apt update && sudo apt upgrade`

    `sudo apt install docker-compose`

- Скачиваем контейнер HLTV

    `sudo docker pull ghcr.io/wesstorn/hltv-files:v1.3`

- Загружаем Hltv-Manager и заходим в него

    `git clone --branch self-hosted https://github.com/WessTorn/HLTV-Manager.git`

    `cd HLTV-Manager`

    Настройка docker-compose конфига

    `nano .env`

    Настраиваем наши HLTV

    `nano hltv-runners.yaml`

- Запускаем сервис

    `sudo docker-compose up -d`

- Docker команды

    `sudo docker-compose up -d` - Запустить в фоне

    `sudo docker-compose up` - Запустить в текущей сессии (показывает логи)

    `sudo docker-compose down` - Остановить сервис

    `sudo docker-compose logs` - Посмотреть логи