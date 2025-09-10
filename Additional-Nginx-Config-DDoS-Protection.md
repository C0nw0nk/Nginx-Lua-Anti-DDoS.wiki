The script will do a very good job at protecting/hardening your Nginx server from attacks.

For those wanting to go a step further and really lock down their Nginx here is some nginx config values you should definetly apply.

# Add lines to limit buffer sizes, thus reducing the potential for buffer overflow attacks:

```
http {
#Inside your HTTP block

client_body_buffer_size 1k;
client_header_buffer_size 1k;
client_max_body_size 1k; #Increase me if you allow file uploads or large post sizes on forums
large_client_header_buffers 2 1k;
}
```

# Turn off server tokens

On areas of nginx / paths or domains you may not have placed the antiddos script to protect the server will tell users what version it is and attackers can use that information as an advantage.

```
http {
#Inside your HTTP block
server_tokens off;
}
```