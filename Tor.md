# Tor .onion and DDoS Attacks

This script can protect Tor services from distributed denial of service attacks.

Run Nginx infront of your Tor service and proxy traffic to your Tor server via Nginx.

Because Tor `.onion` services have dynamic IP addresses we can't rely on the user to send us a IP and refresh / navigate to a new page without the IP changing again, So we use something static that they send us that should not change that we can latch onto what is their `User-Agent` in their Header requests fields.

By Default the script can detect and set what it needs to grant Tor users access without you needing to do anything so you should not need to change anything. [As can be seen Here](https://github.com/C0nw0nk/Nginx-Lua-Anti-DDoS/blob/master/lua/anti_ddos_challenge.lua#L1993)

Example `Torrc` file Tor config to enable built in DDoS protection.
```lua
HiddenServicePort 80 127.0.0.1:80
HiddenServicePoWDefensesEnabled 1 #1 = enable 0 = disable proof of work client side auth puzzle that must be solved to grant access
HiddenServiceEnableIntroDoSDefense 1 #1 = enable 0 = disable ddos defenses
HiddenServiceEnableIntroDoSRatePerSec 100 #rate limit per second 0 = unlimited 100 = 100 requests per second
HiddenServiceEnableIntroDoSBurstPerSec 500 #burst rate per second 0 = unlimited 500 = max of 500 requests per second
HiddenServicePoWQueueRate 250 #rate of rendezvous requests to dispatch per second default: 250
HiddenServicePoWQueueBurst 2500 #maximum burst size for rendezvous requests handled from the priority queue at once. default: 2500
#CompiledProofOfWorkHash auto #0|1|auto default is auto
```

You should leave the following line at its default setting : https://github.com/C0nw0nk/Nginx-Lua-Anti-DDoS/blob/master/lua/anti_ddos_challenge.lua#L627
 
```lua
localized.remote_addr = function() return "auto" end
```

But If you want to run this script for Tor services only and if you don't trust the automated nature of my script you can change it to the following setting.

Modify the following line : https://github.com/C0nw0nk/Nginx-Lua-Anti-DDoS/blob/master/lua/anti_ddos_challenge.lua#L627

To this : 
```lua
localized.remote_addr = function() return "tor" end
```

That will make the script support Tor users only where as under `auto` the script will support Tor clients, Cloudflare Proxied Clients, Direct connections to your server, Litespeed Clients, Proxied clients and more. What is why I advise to leave it at its default setting for best compatibility.

