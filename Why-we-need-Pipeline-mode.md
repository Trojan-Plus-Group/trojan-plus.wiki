The simple answer for the question of title, is **latency**. 

Trojan want to visit its server, it has to establish a TCP connect + TLS handshake, even though using fase_open or SSL reuse, it has higher latency than other proxy software. Follow is example:

I test simplest a single UDP query, dig DNS in linux:

![](https://raw.githubusercontent.com/wiki/Trojan-Plus-Group/trojan-plus//e3a0f00f68bc39b82499c5837c24ae0f.png)

or via a TCP DNS:

![](https://raw.githubusercontent.com/wiki/Trojan-Plus-Group/trojan-plus//367f0cbdaa816f5525b81ca85f65af4b.png)

of course my proxy server pings is about 180ms, so near 350ms was used for TCP and TLS establishing.

Image that if your visit a website, many TCP connections will be establish and drop, every single one spended more than 300ms for proxy, it might be terriable, but good news is that most of web bowser use cocurrency to create TCP, so we won't feel slower than those visitings without proxy.

As I know, most Google Android apps, such as Play Store, Youtube, Photos, would use UDP for prority (it will switch to TCP if UDP failed), so if every single UDP connection has to spend more time... em, cocurrency connection should rescure high latency again.

Pipeline mode is my thought to optimize this problem seems not worth mentioning. After using pipeline, **the latency will be reduced from 500ms to 190ms**, close to ping value:

![](https://raw.githubusercontent.com/wiki/Trojan-Plus-Group/trojan-plus//fb2e7b78ed7095fef90d0f8b7bac8e95.png)

**It's faster than ss (pure encryption TCP) !!**

![](https://raw.githubusercontent.com/wiki/Trojan-Plus-Group/trojan-plus//0602d4bf6c5ff3dab7762db3bf9276e0.png)

(above image is ss udp query)

Pretty cool, ha! Actually this 'pipeline' concept might be known as "multiplexing", many proxy connections try to use one single established TCP.

How to realize, please check my [tech design brief wiki](https://github.com/Trojan-Plus-Group/trojan-plus/wiki/How-to-realize-pipeline-mode-(long-live-connection)).



