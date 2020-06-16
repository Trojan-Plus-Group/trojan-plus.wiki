**Trojan Plus is derived from Trojan, like ShadowsocksR is derived from Shadowsocks.**

You can get a compiling guide [here](https://github.com/Trojan-Plus-Group/trojan-plus/wiki/Compiling) and a configuring guide [here](https://github.com/Trojan-Plus-Group/trojan-plus/wiki/Configure).

## Big Features
* UDP supported for nat run type
* Pipeline Mode
  - [Why we need Pipeline mode?](https://github.com/Trojan-Plus-Group/trojan-plus/wiki/Why-we-need-Pipeline-mode)
  - [How to realize pipeline mode (long live connection)](https://github.com/Trojan-Plus-Group/trojan-plus/wiki/How-to-realize-pipeline-mode-(long-live-connection))
* LoadBalance
  - [Why we need load balance mode?](https://github.com/Trojan-Plus-Group/trojan-plus/wiki/Why-we-need-load-balance-mode) 
  - [How to realize new load balance mode? And why we need to realize it inner software instead of system multi-process?](https://github.com/Trojan-Plus-Group/trojan-plus/wiki/How-to-realize-load-balance-and-configure-it) 
* Proxy ICMP (ping, traceroute)
  - [Can we proxy ICMP message? To transfer ping? ](https://github.com/Trojan-Plus-Group/trojan-plus/wiki/Can-we-proxy-ICMP-message-(To-transfer-ping))

## Did Some Optimizations

Trojan Plus has been optimized from original Trojan, including better loging, avoiding copying and so on, these optimizations do not list here, if you change your proxy app from Trojan to Trojan Plus, you might get more effective in some cases.

## Integratding Android Compiling

Original Trojan project hasn't given any guide to compile it into Android (or iOS) runtime library, but Trojan Plus did. In order to bring good enough running effective in mobile devices, Trojan Plus integrate some parts of [badvpn/tun2sock](https://github.com/Trojan-Plus-Group/badvpn)'s codes, it will transfer data all in user space instead of pass through kernel space, it needs a lot of works, why? All for the beleives: **effectives first**.

If you want to know how to compile Trojan Plus into Android library, please check [make_android.sh](https://github.com/Trojan-Plus-Group/trojan-plus/blob/master/make_android.sh) script and [Trojan Plus Android Libs project](https://github.com/Trojan-Plus-Group/trojan-plus-android-libs).

Later, Trojan Plus Group will publish a Android app, of course open source.