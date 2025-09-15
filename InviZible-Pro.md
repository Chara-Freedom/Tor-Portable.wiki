**InviZible Pro** — имплементация Tor, I2P и DNSCrypt под Android с полностью открытым исходным кодом. Приложение известно тем, что одним из первых внесло изменения в протокол webtunnel, позволяющие обходить блокировку РКН, и этим схоже с Tor Portable. Оно поставляет мосты webtunnel в готовом виде, не требуя их поиска от своего пользователя, поэтому очень легко в настройке. [GitHub репозиторий](https://github.com/Gedsh/InviZible).

# Использование
1. Скачайте [последнюю версию InviZible Pro](https://github.com/Gedsh/InviZible/releases/latest) и установите на телефон. Не качайте с плеймаркета! Программа обновляется в нём с большим опозданием, что сильно влияет на функционал.

2. Зайдите в быстрые настройки и активируйте пункт «Подделать SNI».

![0](https://ipfs.io/ipfs/bafkreid4fadzpu7oevozatrhhqpyqhvlclj2yhazbtpm5yvdbfeoot6uzm)

3. Поменяйте содержимое «Подделать SNI» на sun6-21.userapi.com.

![1](https://ipfs.io/ipfs/bafkreiahxim6shsqwstjdshmzqrwry4rqp6sfmuvzaqx7ow2rhukobz434)

4. Внутри быстрых настроек зайдите в мосты, выберите пункт «Использовать список мостов по умолчанию» и укажите в нём webtunnel. Активируйте все мосты, что предложит приложение.

![2](https://ipfs.io/ipfs/bafkreiferwaw445rexuwt53bxosbrjz2zcoq57whft4kqs7k5r4iik2aty)

5. Если вам нужны самые лучшие из возможных мостов, то в течение продолжительного времени стабильно и быстро работали [эти пять](https://ipfs.io/ipfs/bafybeih53wo2s7wdrp24u5buzgqqgpbtwlve6rclq3st3h6e6omqqv53em/bridges.txt). Их можно добавить через «Использовать свой список мостов — webtunnel — добавить мосты». Добавлять их необходимо по одному.

6. Вернитесь обратно, галочка должна стоять напротив «Скрыть IP с помощью TOR». Dnscrypt в принципе не нужен, но можете его оставить, если не мешает.

![3](https://ipfs.io/ipfs/bafkreigfx4fnl27rckmf7putex4sl3agwalpyeq6a63iqu7ujefdvpnrwq)