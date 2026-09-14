For those who want to view and see statistics of the Anti-DDoS script how many requests blocked how many concurrent requests etc. I made this as an example you can use for your dashboard to read as a `application/json` api output. It supports encrypted/decrypted storage options too as well as storage compression to save disk space / memory.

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

			local localized = {}
			localized.encrypt_storage = 2 --0 = disabled 1 = xor encryption 2 = AES --xor is built in AES requires resty.string library if you use openresty nginx lua builds they come with this compiled
			localized.encrypt_storage_secret = " enigma" --password that encrypts our stored/cached data
			localized.storage_compression = 2 --0 disabled 1 = LuaLZW compression 2 = brotli 3 = zstd 4 = zlib 5 = snappy --https://github.com/C0nw0nk/Nginx-Lua-Anti-DDoS/wiki/Compression-Libraries

			local metrics = ngx.shared.antiddos
			local ddos_counter = ngx.shared.antiddos --ngx.shared.ddos_counter

			local function isnumber(value)
				return tonumber(value) and true or false
			end
			local function check_restyaes()
				if localized.cached_restyaes ~= nil then
					return localized.cached_restyaes
				end
				local pcall = pcall
				local require = require
				localized.cached_restyaes = pcall(require, "resty.aes") --check if resty.aes library exists will be true or false
				--https://github.com/openresty/lua-resty-string#synopsis
				return localized.cached_restyaes
			end
			local function check_lualzw()
				if localized.cached_lualzw ~= nil then
					return localized.cached_lualzw
				end
				local pcall = pcall
				local require = require
				localized.cached_lualzw = pcall(require, "lualzw") --check if lualzw library exists will be true or false
				--https://github.com/Rochet2/lualzw/blob/master/lualzw.lua
				--lua_package_path "./conf/lua/lualzw/?.lua;;";
				return localized.cached_lualzw
			end
			local function check_brotli()
				if localized.cached_brotli ~= nil then
					return localized.cached_brotli
				end
				local pcall = pcall
				local require = require
				localized.cached_brotli = pcall(require, "brotli.encoder") --check if brotli library exists will be true or false
				--choose a brotli ffi package thats nonblocking/asynchronous
				--https://github.com/sjnam/luajit-brotli#installation
				--lua_package_path "./conf/lua/brotli/?.lua;;";
				return localized.cached_brotli
			end
			local function check_zstd()
				if localized.cached_zstd ~= nil then
					return localized.cached_zstd
				end
				local pcall = pcall
				local require = require
				localized.cached_zstd = pcall(require, "zstd") --check if zstd library exists will be true or false
				--choose a zstd ffi package thats nonblocking/asynchronous
				--https://github.com/sjnam/luajit-zstd#installation
				--lua_package_path "./conf/lua/zstd/?.lua;;";
				return localized.cached_zstd
			end
			local function check_zlib()
				if localized.cached_zlib ~= nil then
					return localized.cached_zlib
				end
				local pcall = pcall
				local require = require
				localized.cached_zlib = pcall(require, "resty.zip") --check if zlib library exists will be true or false
				--choose a zlib ffi package thats nonblocking/asynchronous
				--https://github.com/doujiang24/lua-resty-zip
				return localized.cached_zlib
			end
			local function check_snappy()
				if localized.cached_snappy ~= nil then
					return localized.cached_snappy
				end
				local pcall = pcall
				local require = require
				localized.cached_snappy = pcall(require, "resty.snappy") --check if zlib library exists will be true or false
				--choose a snappy ffi package thats nonblocking/asynchronous
				--https://github.com/bungle/lua-resty-snappy/tree/master#installation
				--https://github.com/google/snappy
				return localized.cached_snappy
			end
			local function check_cjson()
				if localized.cached_cjson ~= nil then
					return localized.cached_cjson
				end
				local pcall = pcall
				local require = require
				localized.cached_cjson = pcall(require, "cjson") --check if cjson library exists will be true or false
				--https://github.com/openresty/lua-cjson
				return localized.cached_cjson
			end
			--XOR Encryption/Decryption
			local function xor_crypt(data, key)
				local result = {}
				local key_len = #key
				if type(data) ~= "number" and isnumber(data) ~= true then
					for i=1, #data do
						--Get byte values for data and corresponding key character
						local data_byte = string.byte(data, i)
						local key_byte = string.byte(key, ((i - 1) % key_len) + 1)
						--Perform XOR and convert back to a character and put into a string
						--result[#result+1] = localized.string_char(data_byte ~ key_byte) --not compatible
						result[#result+1] = string.char(bit.bxor(data_byte, key_byte))
					end
					return table.concat(result)
				else
					return data --dont need to encrypt numeric data of hit counts only strings ips and sensative data worth protecting
				end
			end

			local json = nil
			if check_cjson() then
				json = require("cjson")
			end
			local function get_metrics()
				if not metrics then
					return {error = "Metrics not available"}
				end
				if not ddos_counter then
					return {error = "Metrics not available"}
				end

				local json_table, metrics_blocked_ips_table, metrics_js_puzzle_requests, content_cache_table, metrics_keys_table = {}, {}, {}, {}, {} --create tables
				local requests_blocked, total_traffic_blocked, total_traffic_allowed = nil
				metrics_keys_table = metrics:get_keys(0)
				if #metrics_keys_table > 0 then
				for key, value in next, metrics_keys_table do
					local value_dec = value
					local met_val = nil
					--start encryption
					if localized.encrypt_storage == 1 then --attempt to decrypt first
						value_dec = xor_crypt(value_dec, localized.encrypt_storage_secret) --decrypt encrypted xor
						met_val = metrics:get(value)
						if met_val ~= nil and type(met_val) ~= "number" then
							if #met_val > 1000 then --if larger than 1000 bytes
								print("Size of encrypted file = "..#met_val)
								--print(met_val)
								met_val = xor_crypt(met_val, localized.encrypt_storage_secret) --decrypt encrypted xor
								print("Size of decrypted file = "..#met_val)
								--print(met_val)
							end
						end
					end
					if localized.encrypt_storage == 2 and check_restyaes() then
						local aes = require("resty.aes")
						local aes_encryption = aes:new(localized.encrypt_storage_secret)
						--the default cipher is AES 128 CBC with 1 round of MD5
						--for the key and a nil salt
						--you can change this to be more complex for example
						--local aes_encryption = aes:new(localized.encrypt_storage_secret,"MySalt!!", aes.cipher(256,"cbc"), aes.hash.sha512, 5)
						--AES 256 CBC with 5 rounds of SHA-512 for the key
						--and a salt of "MySalt!!"
						--Note: salt can be either nil or exactly 8 characters long
						if aes_encryption:decrypt(value_dec) ~= nil then --pass input to be decrypted first
							value_dec = aes_encryption:decrypt(value_dec) --make output decrypted output
						end
						met_val = metrics:get(value)
						if met_val ~= nil and type(met_val) ~= "number" then
							if #met_val > 1000 then --if larger than 1000 bytes
								print("Size of encrypted file = "..#met_val)
								--print(met_val)
								if aes_encryption:decrypt(met_val) ~= nil then --pass input to be decrypted first
									met_val = aes_encryption:decrypt(met_val) --make output decrypted output
								end
								print("Size of decrypted file = "..#met_val)
								--print(met_val)
							end
						end
					end
					--end encryption
					--start decompresion
					if localized.storage_compression == 1 and check_lualzw() then --LuaLZW compression
						--https://github.com/Rochet2/lualzw/blob/master/lualzw.lua
						--lua_package_path "./conf/lua/lualzw/?.lua;;";
						local lualzw = require("lualzw")
						local value_decompress, err = nil
						value_decompress, err = lualzw.decompress("c"..value_dec)
						if err == nil then
							value_dec = value_decompress
						end
						if met_val ~= nil and type(met_val) ~= "number" then
							if #met_val > 1000 then --if larger than 1000 bytes
								value_decompress, err = lualzw.decompress("c"..met_val)
								if err == nil then
									print("Size after Decompression = "..#value_decompress)
								end
							end
						end
					end
					if localized.storage_compression == 2 and check_brotli() then --Brotli decompression
						local brotli = require("brotli.decoder")
						local decoder = brotli:new()
						local value_decompress, err = nil
						value_decompress, err = decoder:decompress(value_dec)
						if err == nil then
							if decoder:isFinished() then
								decoder:destroy()
							end
							value_dec = value_decompress
						end
						if met_val ~= nil and type(met_val) ~= "number" then
							if #met_val > 1000 then --if larger than 1000 bytes
								value_decompress, err = decoder:decompress(met_val)
								if err == nil then
									print("Size after Decompression = "..#value_decompress)
									if decoder:isFinished() then
										decoder:destroy()
									end
								end
							end
						end
					end
					if localized.storage_compression == 3 and check_zstd() then --ZSTD decompression
						local zstandard = require("zstd")
						local zstd = zstandard:new()
						local value_decompress, err = nil
						value_decompress, err = zstd:decompress(value_dec)
						if err == nil then
							value_dec = value_decompress
							if met_val == nil or type(met_val) == "number" then
								zstd:free()
							end
						end
						if met_val ~= nil and type(met_val) ~= "number" then
							if #met_val > 1000 then --if larger than 1000 bytes
								value_decompress, err = zstd:decompress(met_val)
								if err == nil then
									print("Size after Decompression = "..#value_decompress)
									zstd:free()
								end
							end
						end
					end
					if localized.storage_compression == 4 and check_zlib() then --Zlib decompression
						local zlib = require("resty.zip")
						local value_decompress, err = nil
						local zregex = "^/zs/(.*)/zs/"
						local zsize = string.match(value_dec, zregex)
						if zsize ~= nil then
							value_dec = string.gsub(value_dec, zregex, "") --remove zsize from string
							value_decompress, err = zlib.uncompress(value_dec, tonumber(zsize)) --use original size to uncompress
							if err == nil then
								value_dec = value_decompress
							end
						end
						if met_val ~= nil and type(met_val) ~= "number" then
							local zsize = string.match(met_val, zregex)
							if zsize ~= nil then
								if #met_val > 1000 then --if larger than 1000 bytes
									met_val = string.gsub(met_val, zregex, "") --remove zsize from string
									value_decompress, err = zlib.uncompress(met_val, tonumber(zsize)) --use original size to uncompress
									if err == nil then
										print("Size after Decompression = "..#value_decompress)
									end
								end
							end
						end
					end
					if localized.storage_compression == 5 and check_snappy() then --Snappy decompression
						local snappy = require("resty.snappy")
						local value_decompress, err = nil
						value_decompress, err = snappy.uncompress(value_dec)
						if value_decompress then
							value_dec = value_decompress
						end
						if met_val ~= nil and type(met_val) ~= "number" then
							if #met_val > 1000 then --if larger than 1000 bytes
								value_decompress, err = snappy.uncompress(met_val)
								if value_decompress then
									print("Size after Decompression = "..#value_decompress)
								end
							end
						end
					end
					--end decompression
					if value_dec ~= nil and value_dec == "total_traffic" then
						total_traffic_allowed = ddos_counter:get(value) or 0
					elseif value_dec ~= nil and value_dec == "blocked_total_traffic" then
						total_traffic_blocked = ddos_counter:get(value) or 0
					elseif value_dec ~= nil and value_dec == "blocked_ip" then
						requests_blocked = ddos_counter:get(value) or 0
					end
					if value_dec ~= nil and value_dec ~= "total_traffic" and value_dec ~= "blocked_total_traffic" and value_dec ~= "blocked_ip" then --skip/ignore
						if value_dec:match "^r" then --rate limit ips start with r in storage
							json_table[#json_table+1] = "ip - " .. value_dec:sub(2) .. " - request count = " .. metrics:get(value) --value is key encrypted
						elseif value_dec:match "^pr" then --javascript puzzle rate limit ips start with pr in storage
							metrics_js_puzzle_requests[#metrics_js_puzzle_requests+1] = "ip - " .. value_dec:sub(3) .. " - request count = " .. metrics:get(value) --value is key encrypted
						elseif value_dec:match "^%d" then
							metrics_blocked_ips_table[#metrics_blocked_ips_table+1] = "ip - " .. value_dec .. " - seconds until ban ends = " .. metrics:ttl(value) --value is key encrypted
						else
							content_cache_table[#content_cache_table+1] = "header = " .. value_dec .. " - ttl = " .. metrics:ttl(value) --content cache
						end
					end
				end
				end

				return {
					requests_blocked = rqusts_blocked or 0,
					current_timestamp = ngx.time(),
					total_requests_per_user = json_table,
					ip_addresses_blocked_with_end_time = metrics_blocked_ips_table,
					ip_addresses_js_puzzle_rates = metrics_js_puzzle_requests,
					content_cache = content_cache_table,
					concurrent_users = #metrics_keys_table or 0,
					total_traffic_blocked = total_traffic_blocked or 0,
					total_traffic_allowed = total_traffic_allowed or 0,
				}
			end

			ngx.header.content_type = "application/json"
			ngx.status = 200
			if check_cjson() then
				ngx.say(json.encode(get_metrics()))
			else
				ngx.say("{\"error\":\"no cjson library\"}")
			end
			ngx.exit(200)

		} #end content_by_lua_block

	} #end location block

} #end server block
```