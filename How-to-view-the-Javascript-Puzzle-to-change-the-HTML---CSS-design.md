If you change the following setting to zero `0`

```
--total number of ips active in the block list to trigger I am Under Attack Mode and turn the auth puzzle on automatically
100, --if over 100 ip addresses are currently in the block list for flooding behaviour you are under attack
```

When you visit your site you will see the Javascript authentication puzzle.

If you want to change the HTML design you can change this setting to a higher value then it will allow you to make changes to the design without the page refreshing on you.

```
--[[
Timer to refresh auth page
Time is in seconds only.
]]
localized.refresh_auth = 50000 --changed to a long time so the page wont refresh while making changes
```

Remember to remove any IP addresses you are using to view the auth puzzle from the whitelists. Since whitelists bypass the auth puzzle.

https://github.com/C0nw0nk/Nginx-Lua-Anti-DDoS/blob/master/lua/anti_ddos_challenge.lua#L2123

```
--Test clear the IP whitelists
localized.proxy_header_table = nil
localized.ip_whitelist = nil
```

The HTML / CSS design is located here in the script.

https://github.com/C0nw0nk/Nginx-Lua-Anti-DDoS/blob/master/lua/anti_ddos_challenge.lua#L6372