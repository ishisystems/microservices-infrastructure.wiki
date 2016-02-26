Resolving all dns queries of a hostname with wildcard subdomain to a particular ip.

Add line

    address=/example.com/127.0.0.1

to dnsmasq config file.

Use case : Using HAPROXY with CONSUL-TEMPLATE for internal service discovery of ip + port, resolve the <APP_NAME>.HAPROXY_DOMAIN dns queries to HAPROXY container ip.


