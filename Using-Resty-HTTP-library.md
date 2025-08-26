The script will work without the need for any external libraries but i did build in the option to use them if you like.

To use the resty http library all you need to do is edit your nginx config to include this in your http block `http {`

```
lua_package_path "./conf/lua/lua-resty-http-master/lib/?.lua;;";
```

Then inside the script you can set the resty http boolean to `true, --true to use lua resty.http library if exist`.