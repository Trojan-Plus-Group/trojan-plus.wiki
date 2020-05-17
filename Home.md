_I will optimize trojan if I have time._

## Big Features (Roadmap)
* [Why we need Pipeline mode?](https://github.com/Trojan-Plus-Group/trojan-plus/wiki/Why-we-need-Pipeline-mode)
* [How to realize pipeline mode (long live connection)](https://github.com/Trojan-Plus-Group/trojan-plus/wiki/How-to-realize-pipeline-mode-(long-live-connection))
* [Why we need load balance mode?](https://github.com/Trojan-Plus-Group/trojan-plus/wiki/Why-we-need-load-balance-mode) 
* [How to realize new load balance mode? And why we need to realize it inner software instead of system multi-process?](https://github.com/Trojan-Plus-Group/trojan-plus/wiki/How-to-realize-load-balance-and-configure-it) 
* [Can we proxy ICMP message? To transfer ping? ](https://github.com/Trojan-Plus-Group/trojan-plus/wiki/Can-we-proxy-ICMP-message%3F-(To-transfer-ping))

## Some Optimizations

### Connecting timeout for TCP query. 
ASIO cannot set timeout option for a TCP connect, actually, if you start a async connection to a non-exist address or remote port is not opened, it will be stuck forever, I found that in Windows, I didn't test it in linux, might be same. The [boost official document](https://www.boost.org/doc/libs/1_45_0/doc/html/boost_asio/example/timeouts/async_tcp_client.cpp) suggests use a timer to resolve.

[#refactor connection of out socket as sub-func](https://github.com/yuchting/trojan/commit/46579a9b9de1b7e24f05c5f8d264c8fd41e633bd)


### Avoid log string composing if disabled
By original codes of trojan, log string composing haven't disabled, it must be concat before log level's judgement, so I add a macro.

[#log optimize log a little bit to avoid composing string](https://github.com/yuchting/trojan/commit/0da8dc6e29ea9c720d4ec272ec442872ba4e07c9)

### Add a macro to record where session was destroyed and why
in the [src/core/log.h](https://github.com/yuchting/trojan/blob/dev/src/core/log.h) there are two macro:

output_debug_info_ec <br/>
output_debug_info <br/>

ClientSession, ServerSession should use this macro before destroy.


### UDP nat binding
we should save the udp bind resource once rather than bind and send for many times.

[#nat #udp optimize bind and send way](https://github.com/yuchting/trojan/commit/77e4995c52901dfc1b69e0c3574768200c90c086)


