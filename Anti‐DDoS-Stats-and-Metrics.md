For those who want to view and see statistics of the Anti-DDoS script how many requests blocked how many concurrent requests etc. I made this as an example you can use for your dashboard to read as a `application/json` api output.

Create a location in your nginx config `nginx.conf`

You can access it via `http://[::1]/ddos_stats` or `http://localhost/ddos_stats`
```lua
#http block
# you do not need the following line if you are using
# the ngx_openresty bundle:
# https://github.com/openresty/lua-cjson
lua_package_path "./conf/lua/lua-cjson/lua/cjson/?.lua;;";

server {

	location = /ddos_stats {

		#open content by lua tag
		# for large configurations use
		#content_by_lua_file custom_content.lua #you can make your configurations as big as you like without hitting limits
		content_by_lua_block {
			local metrics = ngx.shared.antiddos
			local ddos_counter = ngx.shared.antiddos --ngx.shared.ddos_counter

			local json = require "cjson"
			local function get_metrics()
				if not metrics then
					return {error = "Metrics not available"}
				end
				if not ddos_counter then
					return {error = "Metrics not available"}
				end

				local json_table = {}
				local metrics_blocked_ips_table = {}
				local metrics_js_puzzle_requests = {}
				local metrics_keys_table = metrics:get_keys(0)
				for key, value in next, metrics_keys_table do
					if value ~= "total_traffic" and value ~= "blocked_total_traffic" and value ~= "blocked_ip" then --skip/ignore
						if value:match "^r" then --rate limit ips start with r in storage
							json_table[#json_table+1] = "ip - " .. value:sub(2) .. " - request count = " .. metrics:get(value)
						elseif value:match "^pr" then --javascript puzzle rate limit ips start with pr in storage
							metrics_js_puzzle_requests[#metrics_js_puzzle_requests+1] = "ip - " .. value:sub(3) .. " - request count = " .. metrics:get(value)
						else --if not value:match "^r" and not value:match "^pr"
							metrics_blocked_ips_table[#metrics_blocked_ips_table+1] = "ip - " .. value .. " - seconds until ban ends = " .. metrics:ttl(value)
						end
					end
				end

				return {
					requests_blocked = ddos_counter:get("blocked_ip") or 0,
					current_timestamp = ngx.time(),
					total_requests_per_user = json_table,
					ip_addresses_blocked_with_end_time = metrics_blocked_ips_table,
					ip_addresses_js_puzzle_rates = metrics_js_puzzle_requests,
					concurrent_users = #metrics_keys_table or 0,
					total_traffic_blocked = ddos_counter:get("blocked_total_traffic") or 0,
					total_traffic_allowed = ddos_counter:get("total_traffic") or 0,
				}
			end

			ngx.header.content_type = "application/json"
			ngx.status = 200
			ngx.say(json.encode(get_metrics()))
			ngx.exit(200)

		} #end content_by_lua_block

	} #end location block

} #end server block
```