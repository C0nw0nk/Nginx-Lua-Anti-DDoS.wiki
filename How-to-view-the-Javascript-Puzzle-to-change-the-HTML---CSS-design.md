There a different methods you can do this just choose one suited to your needs if you are running a production and trying to modify a production enviorment I recommend Method 2.

## Method 1

Using nginx configuration inside your http block you can use `init_by_lua`

```lua
http {

# Override Anti-DDoS script settings with our own
# for large configurations use
#init_by_lua_file custom_settings.lua #you can make your configurations as big as you like without hitting limits
init_by_lua '

if localized_global == nil then --if global not exists
localized_global = {} --define global var that script can read
end
localized_global.secret = " enigma" --nginx config now sets secret key and the script will use the secret key from here
localized_global.credits = 2 --disable ddos credits

--Clear IP whitelists and Flood protection paths to display Javascript Auth puzzle
localized_global.proxy_header_table = {}
localized_global.ip_whitelist = {}
localized_global.merge_proxy_and_ip_whitelist = 0
localized_global.auto_add_server_ip_to_merged_tables = 0
localized_global.anti_ddos_table = {}
localized_global.refresh_auth = 50000 --changed to a long time so the page wont refresh while making changes

';

}
```

The HTML / CSS design is located here in the script.

https://github.com/C0nw0nk/Nginx-Lua-Anti-DDoS/blob/master/lua/anti_ddos_challenge.lua#L9361

## Method 2

You can access your site via `/testing` URL and make your changes to the design on the fly without impacting any other services.

```lua
http {

server {

location = /testing {

#open rewrite by lua tag
# for large configurations use
#rewrite_by_lua_file custom_settings.lua #you can make your configurations as big as you like without hitting limits
rewrite_by_lua '

if localized_global == nil then --if global not exists
localized_global = {} --define global var that script can read
end
localized_global.secret = " enigma" --nginx config now sets secret key and the script will use the secret key from here
localized_global.credits = 2 --disable ddos credits

--Clear IP whitelists and Flood protection paths to display Javascript Auth puzzle
localized_global.proxy_header_table = {}
localized_global.ip_whitelist = {}
localized_global.merge_proxy_and_ip_whitelist = 0
localized_global.auto_add_server_ip_to_merged_tables = 0
localized_global.anti_ddos_table = {}
localized_global.refresh_auth = 50000 --changed to a long time so the page wont refresh while making changes

';

} #end location block

} #end server block

} #end http block
```

The HTML / CSS design is located here in the script.

https://github.com/C0nw0nk/Nginx-Lua-Anti-DDoS/blob/master/lua/anti_ddos_challenge.lua#L9361

## Method 3

Making changes / edits in the script directly.

If you change the following setting to zero `0`

```lua
--total number of ips active in the block list to trigger I am Under Attack Mode and turn the auth puzzle on automatically
100, --if over 100 ip addresses are currently in the block list for flooding behaviour you are under attack
```

When you visit your site you will see the Javascript authentication puzzle.

If you want to change the HTML design you can change this setting to a higher value then it will allow you to make changes to the design without the page refreshing on you.

```lua
--[[
Timer to refresh auth page
Time is in seconds only.
]]
localized.refresh_auth = 50000 --changed to a long time so the page wont refresh while making changes
```

Remember to remove any IP addresses you are using to view the auth puzzle from the whitelists. Since whitelists bypass the auth puzzle.

https://github.com/C0nw0nk/Nginx-Lua-Anti-DDoS/blob/master/lua/anti_ddos_challenge.lua#L2466

```lua
--Test clear the IP whitelists
localized.proxy_header_table = {}
localized.ip_whitelist = {}
localized.merge_proxy_and_ip_whitelist = 0
localized.auto_add_server_ip_to_merged_tables = 0
localized.anti_ddos_table = {}
```

The HTML / CSS design is located here in the script.

https://github.com/C0nw0nk/Nginx-Lua-Anti-DDoS/blob/master/lua/anti_ddos_challenge.lua#L9361