To use this script with MySQL or a NON blocking database is very easy / simple.

```
rewrite_by_lua_block {
    local mysql = require "resty.mysql";
    local db, err = mysql:new()

    db:set_timeout(1000) -- 1 second

    local ok, err, errcode, sqlstate = db:connect{
        host = "127.0.0.1",
        port = 3306,
        database = "my_db",
        user = "my_user",
        password = "my_pwd",
        --pool = "my_connection_pool", --only needed if you use pools
    }

    if not ok then
        ngx.say("Connection to MySQL failed: ", err)
        return
    end

    localized_global = {} --define global var that script can read

    result, err, errcode, sqlstate = db:query("select ...")
    if not result then
        ngx.say("MySQL error: ", err, ".")
            return
    else
        --result found do something
        localized_global.secret = result --nginx will now set secret key via MySQL database
    end

    db:close()
}
```

Well done you are on your way to building your very own CDN just like Cloudflare.

You can find more examples on how to Build your own control panel and database here https://github.com/openresty/lua-resty-mysql#synopsis