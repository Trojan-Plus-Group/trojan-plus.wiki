The simplest answer of this title question is **it's hard to get good bandwidth just in ONE host(IP)**.

After resolving The former [high latency problem](https://github.com/Trojan-Plus-Group/trojan-plus/wiki/Why-we-need-Pipeline-mode%3F) , now I need to resolve this bandwidth problem.

As we know if you have a lot of money you can buy a high bandwidth network road from your ISP, but it's too expensive, cannot afford for personal, so that as a personal, you just buy a single small bandwidth from a VPS service provider, in order to guarantee service quality of all their users, most VPS providers need to limit the single IP bandwidth.

![](https://raw.githubusercontent.com/wiki/Trojan-Plus-Group/trojan-plus//snipaste20200502_102127.png)

### How can we use many hosts to merge their bandwidth?

Actually, this is not new idea in IT industry, it's called **"load balance"**, using multi-hosts to resolve some resources problems, okay, we can use this kind of idea to resolve bandwidth problem. 

I use 2 of VPS to test, let me call them "_vpn_" and "_vpn1_", one of their is limited into 50mbps, but sometime it can be up to 200mbps, the other one, the provider doesn't say limitation but I used it for many years, it hasn't reached 200mbps.

**These two hosts are in same location**, ping value between them is lower than 5 ms, it's important for bandwidth load balance, because I use nat router as a host running trojan, it also proxy DNS udp protocol, if their distance it too far, the one of them proxy DNS resolves IP, and the other connect that IP, it might very very slow.

Before I use new load balance feature, my bandwidth shows as following:

![](https://raw.githubusercontent.com/wiki/Trojan-Plus-Group/trojan-plus//4ebad5f9fb4595ae2a74fbe57e31e234.png)

iftop shows the progress when speedtest.net is testing:

![](https://raw.githubusercontent.com/wiki/Trojan-Plus-Group/trojan-plus//a3a447ca0f9058786a823be344ce5229.png)

you can see one of IP is up to 160mbps+, the other one is not used.

then I start a load balance, my bandwidth:

![](https://raw.githubusercontent.com/wiki/Trojan-Plus-Group/trojan-plus//14b69a0df6581b1ff2ef5d319f5db901.png)

iftop shows two of IP is used for transferring:

![](https://raw.githubusercontent.com/wiki/Trojan-Plus-Group/trojan-plus//315a864fd78be39bc58df6a3eb4cea42.png)

the bandwidth is near 400mbps, cool!

Let me show you how it realized and how config it: [How to realize load balance and configure it](https://github.com/Trojan-Plus-Group/trojan-plus/wiki/How-to-realize-load-balance-and-configure-it)
