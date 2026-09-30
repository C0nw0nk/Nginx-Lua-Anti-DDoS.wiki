# i2p invisible internet project .i2p and DDoS Attacks

This script can protect i2p services from distributed denial of service attacks.

Run Nginx infront of your i2p service and proxy traffic to your i2p server via Nginx.

Because i2p `.i2p` services have dynamic IP addresses we can't rely on the user to send us a IP and refresh / navigate to a new page without the IP changing again, So we use something static that they send us that should not change that we can latch onto what is their `User-Agent` in their Header requests fields.

By Default the script can detect and set what it needs to grant i2p users access without you needing to do anything so you should not need to change anything. [As can be seen Here](https://github.com/C0nw0nk/Nginx-Lua-Anti-DDoS/blob/master/lua/anti_ddos_challenge.lua#L1998)

You should leave the following line at its default setting : https://github.com/C0nw0nk/Nginx-Lua-Anti-DDoS/blob/master/lua/anti_ddos_challenge.lua#L627
 
```lua
localized.remote_addr = function() return "auto" end
```

But If you want to run this script for i2p services only and if you don't trust the automated nature of my script you can change it to the following setting.

Modify the following line : https://github.com/C0nw0nk/Nginx-Lua-Anti-DDoS/blob/master/lua/anti_ddos_challenge.lua#L627

To this : 
```lua
localized.remote_addr = function() return "tor" end
```

That will make the script support i2p users only where as under `auto` the script will support i2p clients, Cloudflare Proxied Clients, Direct connections to your server, Litespeed Clients, Proxied clients and more. What is why I advise to leave it at its default setting for best compatibility.

