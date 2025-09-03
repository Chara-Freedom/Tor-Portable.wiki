**InviZible Pro** — an implementation of Tor, I2P and DNSCrypt for Android with a completely open source code. The application is known for being one of the first to make changes to the webtunnel protocol, allowing to bypass the RKN blocking. It supplies webtunnel bridges ready-made, without requiring their search from its user, so it is very easy to configure. [GitHub repo](https://github.com/Gedsh/InviZible).

# Usage
1. Download [the latest version of InviZible Pro](https://github.com/Gedsh/InviZible/releases/latest) and install it on your phone. Don't download from Play Store! The program is updated in it with a long delay, which greatly affects the functionality.
2. Go to quick settings and activate "spoof SNI".

![0](https://ipfs.io/ipfs/bafkreignz5wdrze4qmtucjyno3fjkzkfnytm6f63bbln3s6ebjgr3ex6zm)

3. Inside quick settings go to bridges, choose "Use bridges default list" and specify webtunnel in it. Activate all bridges that the application offers.

![0](https://ipfs.io/ipfs/bafkreiferwaw445rexuwt53bxosbrjz2zcoq57whft4kqs7k5r4iik2aty)

4. Go back and start Tor.
5. If you are not satisfied with the connection quality, then go back to the bridges and delete the broken one. You will be given the ping values ​​to the bridges. Green ping is good, red ping or no ping is bad, such bridges should be deleted. Also, a broken bridge gives errors in the logs in the TOR section. If you want the best possible bridges, [these five](https://ipfs.io/ipfs/bafybeih53wo2s7wdrp24u5buzgqqgpbtwlve6rclq3st3h6e6omqqv53em/bridges.txt) worked stable and fast for a long time. You can add them via "Use your own bridge list — webtunnel — add bridges". You need to add them one by one.