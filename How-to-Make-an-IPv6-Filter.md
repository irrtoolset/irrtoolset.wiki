# How to Make an IPv6 Filter

If no address family identifier (afi) is mentioned, all filter evaluation defaults to `afi ipv4.unicast`.  You can specify the AFI to force evaluation for a particular address family:

    rtconfig> @rtconfig access_list filter afi ipv6.unicast AS2128
    !
    no ipv6 access-list ipv6-100
    ipv6 access-list ipv6-100 permit 2001:7f8:18::/48 any
    ipv6 access-list ipv6-100 deny any any