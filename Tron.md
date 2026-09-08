Tron node

https://chatgpt.com/c/6a8ffab3-71c0-83ed-ba4e-372f137c78a8

Вначале выполняем команды:

sudo apt update

sudo apt upgrade
Устанавливаем Java 8:

sudo apt install openjdk-8-jdk
Проверить версию Java:

java -version
 
Разворачиваем Lite Fullnode [TRON Database Snapshots — Skip Cold Sync from Genesis](https://developers.tron.network/docs/main-net-database-snapshots#lite-fullnode-snapshots) 

из снепшота: http://34.143.247.77/backup20260824/

Создали папку tron_node командой:

mkdir tron_node 
Копируем с разархивированием на лету командой (ЗАМЕНИТЬ НА СВЕЖИЙ СНЕПШОТ!!!):

wget -q -O - http://34.143.247.77/backup20260907/LiteFullNode_output-directory.tgz | tar -zxvf -
 
Скачиваем вначале лучше к себе и потом при помощью WinSCP заливаем файлы в папку tron_node:

[java-tron/framework/src/main/resources/config.conf at develop · tronprotocol/java-tron](https://github.com/tronprotocol/java-tron/blob/develop/framework/src/main/resources/config.conf) 

https://github.com/tronprotocol/java-tron/releases/download/GreatVoyage-v4.8.2.1/FullNode-x64.jar 

Нужно просто добавить в config.conf параметр:

storage.checkpoint.version = 2,
Лучше добавить его внутрь блока storage { ... }.

Откройте:

nano /home/comp/tron_node/config.conf
В начале файла сейчас у вас примерно так:

storage {
  db.engine = "LEVELDB",
  db.sync = false,
  db.directory = "database",
Сделайте так:

storage {
  db.engine = "LEVELDB",
  db.sync = false,
  db.directory = "database",
  checkpoint.version = 2,
То есть именно внутри storage.

После сохранения проверьте:

grep -n "checkpoint.version" /home/comp/tron_node/config.conf
Должно вывести примерно:

10:  checkpoint.version = 2
 
Далее можно просто запустить ноду, но тогда при выходе из метрминала она остановится, или сделать сервис, и нода будет работать постоянно не зависимо от терминала.

Просто запустить ноду:

java -Xms16G -Xmx16G \
-XX:+UseConcMarkSweepGC \
-XX:ReservedCodeCacheSize=256m \
-XX:MetaspaceSize=256m \
-XX:MaxMetaspaceSize=512m \
-XX:MaxDirectMemorySize=1g \
-XX:+HeapDumpOnOutOfMemoryError \
-XX:NewRatio=2 \
-jar FullNode-x64.jar \
-c config.conf
 
Создать сервис:

sudo nano /etc/systemd/system/tron.service
Вставьте:

[Unit]
Description=TRON Lite FullNode
After=network-online.target
Wants=network-online.target
[Service]
Type=simple
User=comp
Group=comp
WorkingDirectory=/home/comp/tron_node
ExecStart=/usr/bin/java \
-Xms16G \
-Xmx16G \
-XX:+UseConcMarkSweepGC \
-XX:ReservedCodeCacheSize=256m \
-XX:MetaspaceSize=256m \
-XX:MaxMetaspaceSize=512m \
-XX:MaxDirectMemorySize=1g \
-XX:+HeapDumpOnOutOfMemoryError \
-XX:NewRatio=2 \
-jar /home/comp/tron_node/FullNode-x64.jar \
-c /home/comp/tron_node/config.conf
Restart=on-failure
RestartSec=10
LimitNOFILE=65535
[Install]
WantedBy=multi-user.target
Сохраните файл, затем:

sudo systemctl daemon-reload
sudo systemctl enable tron
sudo systemctl start tron
Проверьте:

sudo systemctl status tron
Должно быть примерно:

Active: active (running)

Логи удобно смотреть так:

journalctl -u tron -f
И отдельно проверить процесс:

ps aux | grep '[F]ullNode'
Через минуту проверьте API:

curl -s -X POST http://127.0.0.1:8090/wallet/getnowblock | \
grep -o '"number":[0-9]*' | head -1
И состояние ноды:

curl -s http://127.0.0.1:8090/wallet/getnodeinfo
Чтобы корректно остановить её теперь, используйте уже не Ctrl+C, а:

sudo systemctl stop tron
Запустить:

sudo systemctl start tron
Перезапустить:

sudo systemctl restart tron
А проверить автозапуск:

systemctl is-enabled tron
должно вернуть:

enabled

