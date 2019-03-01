# Download & unzil Consul. Place consul in /usr/local/bin
> `wget "https://releases.hashicorp.com/consul/1.4.2/consul_1.4.2_linux_amd64.zip"`

# Create config folder
```
mkdir /var/lib/consul
mkdir /etc/consul.d
```

# Add your service
> `emacs /etc/consul.d/web.json`
```                                              
	{
	        "service":
	        {
	                "name":"nodejs",
	                "tags":["nodejs"],
	                "port":3003

	        }
	}
```

# Copy contents from:
> `vi /etc/resolv.conf`

# Remove this copy of resolv.conf
> `rm /etc/resolv.conf`

# create new and paste the copied contents from above
> `vi /etc/resolv.conf`

# Add localhost entry on top
> `nameserver 127.0.0.1`

# Install DNS
> `apt install dnsmasq`

# Masks the newly added ip
> `echo "server=/consul/127.0.0.1#8600" > /etc/dnsmasq.d/10-consul`

# On server
> `consul agent -server -bootstrap-expect 1 -data-dir /var/lib/consul -config-dir /etc/consul.d`

# On client
> `consul agent -data-dir /var/lib/consul -config-dir /etc/consul.d -advertise IP_CURR_NODE`

# Join master server
> `consul join 149.165.156.109`

# Restart dns
> `/etc/init.d/dnsmasq restart`

# Check connection (This might now always work)
> `ping nodejs.service.consul`

# Check dns, now  we can directly use: nodejs.service.consul
>`nslookup nodejs.service.consul`
> `dig @127.0.0.1 -p 8600 nodejs.service.consul srv`