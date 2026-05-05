To disable the script inside location blocks or server blocks for specific urls / domains all you can do so with the following.

These locations you apply this to will have no protection from the script.

```lua
location = /testing {

access_by_lua 'return'; #disable anti-ddos script on this location

}

location /path/testing {

access_by_lua 'return'; #disable anti-ddos script on this location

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

Related : [If you do not want to disable the entire script and want to disable specific functions check this out](https://github.com/C0nw0nk/Nginx-Lua-Anti-DDoS/wiki/Disable-specific-Functions---Modules-of-the-script-on-paths)