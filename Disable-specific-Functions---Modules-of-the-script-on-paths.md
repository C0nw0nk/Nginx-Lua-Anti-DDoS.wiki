So to disable specific functions of the script lets say you want to keep WAF firewall checks running and you want to disable IP address flooding checks you can do so like this.

```
location = /testing {

#open set by lua tag
set_by_lua $localized_global '

local load = load
local localized_global = [[localized_global = {} --define global var that script can read
localized_global.anti_ddos_table = nil --disable anti-ddos flood checks
localized_global.credits = 2 --disable ddos credits
]]
return load(localized_global,"=localized_global_settings1")() --loadstring to run lua code from our set ngx variable

'; #close set by lua tag

}

location /path/testing {

#open set by lua tag
set_by_lua $localized_global '

local load = load
local localized_global = [[localized_global = {} --define global var that script can read
localized_global.anti_ddos_table = nil --disable anti-ddos flood checks
localized_global.credits = 2 --disable ddos credits
localized_global.content_cache = nil --disable content caching
localized_global.WAF_Header_Request_table = nil --disable WAF Header checks
]]
return load(localized_global,"=localized_global_settings2")() --loadstring to run lua code from our set ngx variable

'; #close set by lua tag

}

### etc add your other locations and check nginx docs for regex examples like this
# Exact match - highest priority, no further matching
#location = /images {
# Prefix match that stops regex evaluation
#location ^~ /images {
# Case-sensitive regex
#location ~ \.(jpg|png|gif)$ {
# Case-insensitive regex  
#location ~* \.(jpg|png|gif)$ {
```

Related : [Disable entire script on specific locations / paths](https://github.com/C0nw0nk/Nginx-Lua-Anti-DDoS/wiki/Disable-Script-on-specific-paths---locations)