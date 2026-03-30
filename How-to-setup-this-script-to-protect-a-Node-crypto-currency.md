So any crypto currency node you run be it Monero `XMR` or Bitcoin `BTC` Ethereum `ETH` etc when you setup your node daemon you can choose to use a custom port.

Then using Nginx you can use proxy_pass to protect the Publicly available Port you give to people to use the node. That way Nginx passes traffic to your node and you can use the DDoS protection of this script to protect your node from bad actors.

So with Monero nodes as a example the default port is

```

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
	}
	
}

```