This example is to show how like with the MySQL Database usage you can cache results to improve performance and save your MySQL server from heavy traffic loads. https://github.com/C0nw0nk/Nginx-Lua-Anti-DDoS/wiki/MySQL-Database-example

# With MySQL Cache Example

```lua
#http block
#Initialize a shared Lua cache for SQL queries
lua_shared_dict SqlQueries 10m;

rewrite_by_lua_block {

local Query = ngx.shared.SqlQueries
if not result then
result = nil
end
local QResult = Query:get(result) -- disable this line disables the cache
if not QResult then
		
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

    result, err, errcode, sqlstate = db:query("select ...") --result is a global var so cache can work
    if not result then
        ngx.say("MySQL error: ", err, ".")
            return
    else
        --result found do something
        localized_global.secret = result --nginx will now set secret key via MySQL database
    end

    -- put it into the connection pool of size 100,
    -- with 10 seconds max idle timeout
    local ok, err = db:set_keepalive(10000, 100)
    if not ok then
        --ngx.say("failed to set keepalive: ", err)
        db:close()
        return
    end

    -- or just close the connection right away:
    -- local ok, err = db:close()
    -- if not ok then
    --     ngx.say("failed to close: ", err)
    --     return
    -- end

else
	localized_global = {} --define global var that script can read
	localized_global.secret = QResult --nginx will now set secret key via Cached MySQL database result
end

}
```