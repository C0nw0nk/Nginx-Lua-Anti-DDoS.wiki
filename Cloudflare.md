# Cloudflare

Modify the following line : https://github.com/C0nw0nk/Nginx-Lua-Anti-DDoS/blob/master/lua/anti_ddos_challenge.lua#L62

To this : 
```
local remote_addr = ngx.var.http_cf_connecting_ip
```