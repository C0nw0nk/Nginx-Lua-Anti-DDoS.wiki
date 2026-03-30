So any crypto currency node you run be it Monero `XMR` or Bitcoin `BTC` Ethereum `ETH` etc when you setup your node daemon you can choose to use a custom port change the default port to custom one that nobody knows or will use and then we use `proxy_pass` inside nginx to protect the public facing port traffic.

Using Nginx you can use `proxy_pass` to protect the Publicly available Port you give to people to use the node. That way Nginx passes traffic to your node and you can use the DDoS protection of this script to protect your node from bad actors aswell as manipulate the node traffic outputs via [Here](https://github.com/C0nw0nk/Nginx-Lua-Anti-DDoS/blob/master/lua/anti_ddos_challenge.lua#L416) as you can see you can change the Node daemon outputs on the fly using the script.

So with Monero nodes as a example the default port is

```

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