The script works without the need for the resty core library but in case you like the features or functions you can use the library like so.

To use the resty core library all you need to do is edit your nginx config to include this in your http block `http {`

```lua
lua_package_path "./conf/lua/lua-resty-core/lib/?.lua;;";
```

Then inside the script make any changes or additions you like.