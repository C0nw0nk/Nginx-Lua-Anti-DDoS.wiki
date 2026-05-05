To use this script with Redis is very simple / easy.

```lua
    # you do not need the following line if you are using
    # the OpenResty bundle:
    lua_package_path "/path/to/lua-resty-redis/lib/?.lua;;";

    server {
        location /test {
            # need to specify the resolver to resolve the hostname
            resolver 8.8.8.8;

            rewrite_by_lua_block {
                local redis = require "resty.redis"
                local red = redis:new()

                red:set_timeouts(1000, 1000, 1000) -- 1 sec

                -- or connect to a unix domain socket file listened
                -- by a redis server:
                --     local ok, err = red:connect("unix:/path/to/redis.sock")

                -- connect via ip address directly
                local ok, err = red:connect("127.0.0.1", 6379)

                if not ok then
                    ngx.say("failed to connect: ", err)
                    return
                end

				localized_global = {} --define global var that script can read

                ok, err = red:set("secret", " enigma")
                if not ok then
                    ngx.say("failed to set secret key: ", err)
                    return
                end

                --ngx.say("set result: ", ok)

                local res, err = red:get("secret")
                if not res then
                    ngx.say("failed to get dog: ", err)
                    return
				else
					--result found do something
					localized_global.secret = res --nginx will now set secret key via Redis Database
                end

                if res == ngx.null then
                    ngx.say("dog not found.")
                    return
                end

                --ngx.say("secret key: ", res)

                -- put it into the connection pool of size 100,
                -- with 10 seconds max idle time
                local ok, err = red:set_keepalive(10000, 100)
                if not ok then
                    ngx.say("failed to set keepalive: ", err)
                    return
                end

                -- or just close the connection right away:
                -- local ok, err = red:close()
                -- if not ok then
                --     ngx.say("failed to close: ", err)
                --     return
                -- end
            }
        }
    }
```

Well done you are on your way to building your very own CDN just like Cloudflare.

How to setup Redis with caching example https://github.com/C0nw0nk/Nginx-Lua-Anti-DDoS/wiki/Redis-Cache-setup-example

You can find more examples on how to Build your own control panel and database here https://github.com/openresty/lua-resty-redis#synopsis