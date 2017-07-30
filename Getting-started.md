# Installation
```sh
git clone https://github.com/21-23/_qd
cd _qd
./clone.sh
docker-compose build # might take a while, keep calm
docker-compose up messenger
docker-compose up state-service
docker-compose up sandbox-service
docker-compose up front-service
docker-compose up init-service # docker-compose stop init-service after finish
open http://2123.dev:3000/game-master.html?sessionId=_qd-dev-kk # make sure you have 127.0.0.1 -> 2123.dev alias in your hosts file
```