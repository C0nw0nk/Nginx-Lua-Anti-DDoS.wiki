Welcome to the Lua Anti-DDoS wiki!

# Setup

- [x] [Installation for this script to your server](installation)

[You must change this default configuration value](https://github.com/C0nw0nk/Nginx-Lua-Anti-DDoS/blob/master/lua/anti_ddos_challenge.lua#L48) The reason is so that the encryption method of cookies and puzzle variables etc can not be guessed by bots keeping the script dynamic so set it as something unique and random for maximum security.

```
--[[
This is a password that encrypts our puzzle and cookies unique to your sites and servers you should change this from the default.
]]
local secret = " enigma" --Signature secret key --CHANGE ME FROM DEFAULT!
```

## Cloudflare

- [x] [Setup / usage for your server behind Cloudflares proxy service](cloudflare)

## Tor .onion hidden services

- [x] [Setup / usage for your server with Tor .onion service](tor)

## Litespeed / Litespeedtech / Openlitespeed web servers

- [x] [Setup / usage for Litespeed web servers](litespeed)