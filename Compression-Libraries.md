These are the compression libraries i built in support for you can easily change the code to use different ones or add additional ones :)

# LuaLZW

To setup LuaLZW download the file `lualzw.lua` from the github page and put the file into a `lualzw` folder and add the path to your nginx config like example below.
```lua
#Usage https://github.com/Rochet2/lualzw/blob/master/lualzw.lua
lua_package_path "./conf/lua/lualzw/?.lua;;"; #lualzw folder should contain lualzw.lua file for this to work
```

# Brotli

```lua
#Usage https://github.com/sjnam/luajit-brotli#installation
lua_package_path "./conf/lua/brotli/?.lua;;";
```

You can alter the following line to change the compression strength [here](https://github.com/C0nw0nk/Nginx-Lua-Anti-DDoS/blob/master/lua/anti_ddos_challenge.lua#L235)

```lua
localized.storage_compression_ratio = 1 --depending on your above choice different ratios for different libraries example (brotli = 0 lowest highest = level 11)(ZSTD = 1 lowest highest = level 22)(zlib = 1 lowest highest = level 9)
```

# ZSTD ZStandard

```lua
#Usage https://github.com/sjnam/luajit-zstd#installation
lua_package_path "./conf/lua/zstd/?.lua;;";
```

You can alter the following line to change the compression strength [here](https://github.com/C0nw0nk/Nginx-Lua-Anti-DDoS/blob/master/lua/anti_ddos_challenge.lua#L235)

```lua
localized.storage_compression_ratio = 1 --depending on your above choice different ratios for different libraries example (brotli = 0 lowest highest = level 11)(ZSTD = 1 lowest highest = level 22)(zlib = 1 lowest highest = level 9)
```

# Resty.zip

To use resty.zip libzip compression you can obtain the package from the github page below.

```lua
#Usage https://github.com/doujiang24/lua-resty-zip
lua_package_path "./conf/lua/lua-resty-zip-master/lib/?.lua;;";
```

You can alter the following line to change the compression strength [here](https://github.com/C0nw0nk/Nginx-Lua-Anti-DDoS/blob/master/lua/anti_ddos_challenge.lua#L235)

```lua
localized.storage_compression_ratio = 1 --depending on your above choice different ratios for different libraries example (brotli = 0 lowest highest = level 11)(ZSTD = 1 lowest highest = level 22)(zlib = 1 lowest highest = level 9)
```

# Snappy

```lua
#https://github.com/bungle/lua-resty-snappy
lua_package_path "./conf/lua/lua-resty-snappy-master/lib/?.lua;;";
```

# Multiple

```lua
lua_package_path "./conf/lua/brotli/?.lua;./conf/lua/zstd/?.lua;./conf/lua/lua-resty-snappy-master/lib/?.lua;./conf/lua/lualzw/?.lua;./conf/lua/lua-resty-zip-master/lib/?.lua;;";
```