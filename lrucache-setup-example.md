
```lua
http {
#http block
# you do not need the following line if you are using
# the OpenResty bundle:
# https://github.com/openresty/lua-resty-lrucache
lua_package_path "./conf/lua/lua-resty-lrucache/lib/?.lua;;";

init_by_lua_block {
	if localized_global == nil then --if global not exists
		localized_global = {} --define global var that script can read
	end
	local libcached = require "resty.lrucache"
	--local libcached = require "resty.lrucache.pureffi" --alternative option
	localized_global.lrucache = libcached.new(100) --The `100` argument specifies the maximal number of items this cache can hold.

--[[ usage
inside script where you would use `ngx.shared.dict` like `localized.ngx.shared.html_cache`
you can instead use `localized_global.lrucache` and you are using lrucache :)
]]
}

access_by_lua_file anti_ddos_challenge.lua;

server {

# stufff

} #end server block

} #end http block
```