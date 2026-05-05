You can use this to protect any nodes or RPC Daemons from DDoS attacks.
 
So any crypto currency node you run be it Monero `XMR` or Bitcoin `BTC` Ethereum `ETH` etc when you setup your node daemon you can choose to use a custom port change the default port to custom one that nobody knows or will use and then we use `proxy_pass` inside nginx to protect the public facing port traffic.

Using Nginx you can use `proxy_pass` to protect the Publicly available Port you give to people to use the node. That way Nginx passes traffic to your node and you can use the DDoS protection of this script to protect your node from bad actors aswell as manipulate the node traffic outputs via [Here](https://github.com/C0nw0nk/Nginx-Lua-Anti-DDoS/blob/master/lua/anti_ddos_challenge.lua#L416) as you can see you can change the Node daemon outputs on the fly using the script.

So with Monero nodes as a example the default port is

```lua

http {

#shared memory addresses in http block
lua_shared_dict antiddos 70m; #Anti-DDoS shared memory zone to track requests per each unique user
lua_shared_dict antiddos_blocked 70m; #Anti-DDoS shared memory where blocked users are put
lua_shared_dict ddos_counter 10m; #Anti-DDoS shared memory zone to track total number of blocked users
lua_shared_dict jspuzzle_tracker 70m; #Anti-DDoS shared memory zone monitors each unique ip and number of times they stack up failing to solve the puzzle

#nginx config settings etc
access_by_lua_file anti_ddos_challenge.lua;
#more config settings and some server stuff

server {

	listen 18081; #Nginx now uses this port
	server_name 127.0.0.1;
	
	location / {
		proxy_set_header           Connection "Keep-Alive";
		proxy_set_header Cache-Control: no-cache;
		add_header Content-Type application/json;
		proxy_http_version         1.1;
		proxy_connect_timeout      360;
		proxy_read_timeout         360;
		proxy_pass_header          Date;
		proxy_pass_header          Server;
		#proxy_pass_header          Authorization;
		#proxy_set_header           Authorization $http_authorization;
		proxy_set_header           Accept-Encoding "";
		proxy_set_header           X-Real-IP $remote_addr;
		proxy_set_header           X-Forwarded-For $proxy_add_x_forwarded_for;
		proxy_pass_request_headers on;
		proxy_set_header           Host $host;
		proxy_set_header           X-Forwarded-Host $host:$server_port;
		
		
		proxy_pass http://127.0.0.1:18083; #Our Nodes Custom port we set but nobody should know or use but us
	

	} #end location block
	
} #end server block

} #end http block

```

<details>
<summary>Spoiler : Example of Node output manipulation using script</summary>

```lua

## Example JSON output https://monero.stackwallet.com:18081/get_info
# https://monero.stackwallet.com:18081/json_rpc
## Full list of Node daemon request options https://www.getmonero.org/resources/developer-guides/daemon-rpc.html

http {

#shared memory addresses in http block
lua_shared_dict antiddos 70m; #Anti-DDoS shared memory zone to track requests per each unique user
lua_shared_dict antiddos_blocked 70m; #Anti-DDoS shared memory where blocked users are put
lua_shared_dict ddos_counter 10m; #Anti-DDoS shared memory zone to track total number of blocked users
lua_shared_dict jspuzzle_tracker 70m; #Anti-DDoS shared memory zone monitors each unique ip and number of times they stack up failing to solve the puzzle

#nginx config settings etc
access_by_lua_file anti_ddos_challenge.lua;
#more config settings and some server stuff

server {

	listen 18081; #Nginx now uses this port
	server_name 127.0.0.1;
	
	location / {

#open rewrite by lua tag
# for large configurations use
#rewrite_by_lua_file custom_settings.lua #you can make your configurations as big as you like without hitting limits
rewrite_by_lua '

localized_global = {} --define global var that script can read
localized_global.credits = 2 --disable ddos credits
localized_global.content_cache = {
	{
		".*", --regex match any site / path
		"application/json", --content-type node uses is application/json
		--lua_shared_dict html_cache 10m; #HTML pages cache
		"",--localized.ngx.shared.html_cache, --shared cache zone to use or empty string to not use "" lua_shared_dict html_cache 10m; #HTML pages cache
		60, --ttl for cache or ""
		1, --enable logging 1 to enable 0 to disable
		{200,206,}, --response status codes to cache
		{"GET",}, --request method to cache
		{ --bypass cache on cookie use nil or empty string "" to not bypass on cookies
			{
				".*", --cookie name regex ".*" for any cookie
				".*", --cookie value ".*" for any value
				0, --0 guest user cache only 1 both guest and logged in user cache useful if logged_in cookie is present then cache key will include cookies
			},
			--{"logged_in","1",0,},
		}, --bypass cache on cookie
		{"/login.html","/administrator","/admin*.$",}, --bypass cache urls use nil or empty string "" to not bypass on urls
		1, --Send cache status header X-Cache-Status: HIT, X-Cache-Status: MISS
		1, --if serving from cache or updating cache page remove cookie headers (for dynamic sites you should do this to stay as guest only cookie headers will be sent on bypass pages)
		localized.request_uri, --url to use you can do "/index.html", as an example localized.request_uri is best.
		false, --true to use lua resty.http library if exist if you set this to true you can change localized.request_uri above to "https://www.google.com/", as an example.
		{ --Content Modifier Modification/Minification / Minify HTML output
			--Usage :
			--Regex, Replacement
			--Text, Replacement
			--You can use this to alter contents of the page output.
			--Example :
			--{"replace me", " with me! ",},
			--{"</head>", "<script type='text/javascript' src='../jquery.min.js'></script></head>",} --inject javascript into html page
			--{"<!--[^>]-->", "",}, --remove nulled out html example !! I DO NOT RECOMMEND REMOVING COMMENTS, THIS COULD BREAK YOUR ENTIRE WEBSITE FOR OLD BROWSERS, BE AWARE
			--{"(//[^.*]*.\n)", "",}, -- Example: this //will remove //comments (result: this remove)
			--{"(/%*[^*]*%*/)", "",}, -- Example: this /*will*/ remove /*comments*/ (result: this remove)
			--{"<style>(.*)%/%*(.*)%*%/(.*)</style>", "<style>%1%3</style>",},
			--{"<script>(.*)%/%*(.*)%*%/(.*)</script>", "<script>%1%3</script>",},
			--{"[ \t]+$", "",}, --remove break lines (execution order of regex matters keep this last)
			--{"<!%-%-[^%[]-->", "",},
			--{"%s%s+", " ",},
			--{"\n\n*", " ",},
			--{"\n*$", ""},
		},
		"", --1e+6, --Maximum content size to cache in bytes 1e+6 = 1MB content larger than this wont be cached empty string "" to skip
		"", --Minimum content size to cache in bytes content smaller than this wont be cached empty string "" to skip
		{"content-type","content-range","content-length","etag","last-modified","set-cookie",}, --headers you can use this to specify what headers you want to keep on your cache HIT/UPDATING output
		--Request header forwarding / overrides :
		--the way ngx.location.capture works with request headers is it forwards your browser request headers to the ngx.location you can remove them using a table by setting the request header from your browser to nil
		--you can over ride your browsers request headers being sent to the backend using a table any headers your browser sends that is not specified in the table will not be overridden and will still go to the ngx location as is.
		--nil,--nil or empty table to use browsers request headers
		{ --override browsers request headers
			--["Content-Type"] = "application/x-www-form-urlencoded", --add this header to request being sent to backend
			--["Accept"] = localized.ngx_req_get_headers()["Accept"], --override this header being sent with the contents of browsers accept value
			--["host"] = "www.google.com", --override this header to request being sent to backend
			--["priority"] = "", --remove this header from the request being sent to the backened
		},
	}
}
'; #close rewrite by lua tag

		proxy_set_header           Connection "Keep-Alive";
		proxy_set_header Cache-Control: no-cache;
		add_header Content-Type application/json;
		proxy_http_version         1.1;
		proxy_connect_timeout      360;
		proxy_read_timeout         360;
		proxy_pass_header          Date;
		proxy_pass_header          Server;
		#proxy_pass_header          Authorization;
		#proxy_set_header           Authorization $http_authorization;
		proxy_set_header           Accept-Encoding "";
		proxy_set_header           X-Real-IP $remote_addr;
		proxy_set_header           X-Forwarded-For $proxy_add_x_forwarded_for;
		proxy_pass_request_headers on;
		proxy_set_header           Host $host;
		proxy_set_header           X-Forwarded-Host $host:$server_port;
		
		
		proxy_pass http://127.0.0.1:18083; #Our Nodes Custom port we set but nobody should know or use but us
	

	} #end location block
	
} #end server block

} #end http block

```

</details>