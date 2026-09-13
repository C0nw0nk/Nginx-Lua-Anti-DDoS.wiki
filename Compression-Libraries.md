These are the compression libraries i built in you can easily change the code to use different ones.

# LuaLZW

To setup LuaLZW download the file `lualzw.lua` from the github page and put the file into a `lualzw` folder and add the path to your nginx config like example below.
```lua
#Usage https://github.com/Rochet2/lualzw/blob/master/lualzw.lua
lua_package_path "./conf/lua/lualzw/?.lua;;"; #lualzw folder should contain lualzw.lua file for this to work
```

# Resty.zip

To use resty.zip libzip compression you can obtain the package from the github page below.

```lua
#Usage https://github.com/doujiang24/lua-resty-zip
lua_package_path "./conf/lua/lua-resty-zip-master/lib/?.lua;;";
```

You can have both libraries at the same time like follows.
```lua
lua_package_path "./conf/lua/lualzw/?.lua;./conf/lua/lua-resty-zip-master/lib/?.lua;;";
```

# ZSTD ZStandard

```lua
#Usage https://github.com/sjnam/luajit-zstd#installation
lua_package_path "./conf/lua/zstd/?.lua;;";
```

# Brotli

```lua
#Usage https://github.com/sjnam/luajit-brotli#installation
lua_package_path "./conf/lua/brotli/?.lua;;";
```