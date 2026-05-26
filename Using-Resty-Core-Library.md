The script works without the need for the resty core library but in case you like the features or functions you can use the library like so.

To use the resty core library all you need to do is edit your nginx config to include this in your http block `http {`

```lua
# https://github.com/openresty/lua-resty-core
lua_package_path "./conf/lua/lua-resty-core/lib/?.lua;;";
```

Then inside the script make any changes or additions you like.

If you have multiple libraries or packages you can load multiple in like this.
```lua
# https://github.com/openresty/lua-resty-core
lua_package_path "./conf/lua/lua-resty-redis/lib/?.lua;./conf/lua/lua-resty-lrucache/lib/?.lua;./conf/lua/lua-resty-memcached/lib/?.lua;;";
```