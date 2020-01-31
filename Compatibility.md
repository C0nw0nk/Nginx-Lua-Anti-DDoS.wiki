# Dynamic IP for most compatibility with services infront of your server

So If you use Cloudflare as an Example infront of your server but your server also accepts traffic that does not get proxied through Cloudflares service and you need to support those connections aswell as Tor users too you can do so like this to make sure this script supports as many services running at the same time on your server as possible.

Modify the following line : https://github.com/C0nw0nk/Nginx-Lua-Anti-DDoS/blob/master/lua/anti_ddos_challenge.lua#L62

To this : 

```
--[[
Unique id to identify each individual user and machine trying to access your website IP address works well.

ngx.var.http_cf_connecting_ip --If you proxy your traffic through cloudflare use this
ngx.var.http_x_forwarded_for --If your traffic is proxied through another server / service.
ngx.var.remote_addr --Users IP address
ngx.var.binary_remote_addr --Users IP address in binary
ngx.var.http_user_agent --use this to protect Tor servers from DDoS

You can combine multiple if you like. You can do so like this.
local remote_addr = ngx.var.remote_addr .. ngx.var.http_user_agent
]]
local remote_addr = ngx.var.remote_addr --Users IP address

if ngx.var.http_x_forwarded_for ~= nil then
remote_addr = ngx.var.http_x_forwarded_for
end
if ngx.var.http_cf_connecting_ip ~= nil then
remote_addr = ngx.var.http_cf_connecting_ip
end
```

What this will do is if you get direct traffic to your server it will use the clients IP address.

If you get proxied traffic to your server their IP address will be set as what the proxy server tells us their IP is.

If you get traffic through Cloudflares proxy it will set their IP address as what Cloudflare tells us their IP address is.