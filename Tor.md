# Tor .onion and DDoS Attacks

This script can protect Tor services from distributed denial of service attacks.

Run Nginx infront of your Tor service and proxy traffic to your Tor server via Nginx.

Because Tor `.onion` services have dynamic IP addresses we can't rely on the user to send us a IP and refresh / navigate to a new page without the IP changing again, So we use something static that they send us that should not change that we can latch onto what is their `User-Agent` in their Header requests fields.

By Default the script can detect and set what it needs to grant Tor users access without you needing to do anything so you should not need to change anything. [As can be seen Here](https://github.com/C0nw0nk/Nginx-Lua-Anti-DDoS/blob/master/lua/anti_ddos_challenge.lua#L1880)

Example Tor config to enable built in DDoS protection.
```
HiddenServicePort 80 127.0.0.1:801
HiddenServiceVersion 3
HiddenServiceNumIntroductionPoints 20
HiddenServicePoWDefensesEnabled 1
HiddenServiceEnableIntroDoSDefense 1
HiddenServiceEnableIntroDoSRatePerSec 100
HiddenServiceEnableIntroDoSBurstPerSec 500
```

You should leave the following line at its default setting : https://github.com/C0nw0nk/Nginx-Lua-Anti-DDoS/blob/master/lua/anti_ddos_challenge.lua#L531
 
```
localized.remote_addr = "auto"
```

But If you want to run this script for Tor services only and if you don't trust the automated nature of my script you can change it to the following setting.

Modify the following line : https://github.com/C0nw0nk/Nginx-Lua-Anti-DDoS/blob/master/lua/anti_ddos_challenge.lua#L531

To this : 
```
localized.remote_addr = "tor"
```

That will make the script support Tor users only where as under `auto` the script will support Tor clients, Cloudflare Proxied Clients, Direct connections to your server, Litespeed Clients, Proxied clients and more. What is why I advise to leave it at its default setting for best compatibility.

