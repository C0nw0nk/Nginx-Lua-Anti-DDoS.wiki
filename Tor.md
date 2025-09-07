# Tor .onion and DDoS Attacks

This script can protect Tor services from distributed denial of service attacks.

Run Nginx infront of your Tor service and proxy traffic to your Tor server via Nginx.

Because Tor `.onion` services have dynamic IP addresses we can't rely on the user to send us a IP and refresh / navigate to a new page without the IP changing again, So we use something static that they send us that should not change that we can latch onto what is their `User-Agent` in their Header requests fields.

By Default the script can detect and set what it needs to grant Tor users access without you needing to do anything so you should not need to change anything.

You should leave the following line at its default setting : https://github.com/C0nw0nk/Nginx-Lua-Anti-DDoS/blob/master/lua/anti_ddos_challenge.lua
 
```
localized.remote_addr = "auto"
```

But If you want to run this script for Tor services only and if you don't trust the automated nature of my script you can change it to the following setting.

Modify the following line : https://github.com/C0nw0nk/Nginx-Lua-Anti-DDoS/blob/master/lua/anti_ddos_challenge.lua

To this : 
```
localized.remote_addr = "tor"
```

That will make the script support Tor users only where as under `auto` the script will support Tor clients, Cloudflare Proxied Clients, Direct connections to your server, Litespeed Clients, Proxied clients and more. What is why I advise to leave it at its default setting for best compatibility.


To ensure the javascript puzzle protects your Tor service. Change these values to `0` to turn on the javascript puzzle.

`localized.anti_ddos_table = {`

```
		--Automatic I am Under Attack Mode - authentication puzzle to automatically enable when ddos detected
		--1 to enable 0 to disable
		0,

		--total number of ips active in the block list to trigger I am Under Attack Mode and turn the auth puzzle on automatically
		0, --if over 100 ip addresses are currently in the block list for flooding behaviour you are under attack
```