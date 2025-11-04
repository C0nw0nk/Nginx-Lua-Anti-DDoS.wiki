For those who want to view and see stats i made this as an example you can use for your dashboard to read as a `application/json` api output.

```
location = /ddos_stats {
	content_by_lua_block {
		local metrics = ngx.shared.antiddos
		local ddos_counter = ngx.shared.ddos_counter

		local json = require "cjson"
		local function get_metrics()
			if not metrics then
				return {error = "Metrics not available"}
			end
			if not ddos_counter then
				return {error = "Metrics not available"}
			end
			
			local json_table = {}
			for key, value in next, metrics:get_keys(0) do
				ngx.log(ngx.STDERR, key .. " and " .. value)
				json_table[#json_table+1] = "ip - " .. value .. " - request count " .. metrics:get(value)
			end
			
			return {
				requests_blocked = ddos_counter:get("blocked_ip") or 0,
				current_timestamp = ngx.time(),
				total_requests_per_user = json_table,
				concurrent_users = #metrics:get_keys(0) or 0,
			}
		end

		ngx.header.content_type = "application/json"
		ngx.status = 200
		ngx.say(json.encode(get_metrics()))
		ngx.exit(200)
	}
}
```