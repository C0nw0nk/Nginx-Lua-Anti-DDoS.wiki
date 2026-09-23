The WAF in the script can be found here. https://github.com/C0nw0nk/Nginx-Lua-Anti-DDoS/blob/master/lua/anti_ddos_challenge.lua#L1112

As an example you if you run a crypto chain website allowing wallet access / connections and you want to blacklist / block wallets from being able to use your service for transactions if they are hackers phising or exploiting your bridges you can block them like so.

```lua
localized.WAF_POST_Request_table = {
	{
		"^1A1zP1eP5QGefi2DMPTfTL5SLmv7DivfNa$", --match post data in requests with value Satoshi's wallet address
		".*", --matching any
	},
	{
		"^name3$", --regex match
		"^.*$", --regex or exact match
	},
}
```