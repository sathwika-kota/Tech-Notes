DNS  converts names -> IP addresses

humans use : google.com
computers use : 142.250.x.x

when u type : 
```
google.com
```
this happens :
```
1. u r system asks : "Do i already know this IP ?"
2. if not -> ask DNS server
3. DNS replies: "google.com = 142.250.x.x"
4. Your system connects to that IP      
```

#### Where is DNS configured in Linux ?
```
cat /etc/resolv.conf
```

![[linuxConfig's/images/dns.png]]
These nameserver's are your ISP's DNS servers (1st 3 are IPv4 remaining are IPv6)(internet service provider - whoever gives you wifi (local))
when you do `ping google.com` u r system asks 119.235.51.170 "wt is google.com's IP?"

`Bad DNS = Internet feels broken`
##### Where do they come from ?
from DHCP ( u r network /router)
[[output Explanation]]

so far ....
```
WiFi connect
   ↓
DHCP gives config
   ↓
You get IP + Gateway + DNS
   ↓
You type google.com
   ↓
DNS (resolv.conf) → gives IP (-> DHCP gives DNS info which networkmanager/ systemd-resolves writes in resolv.conf)
   ↓
ping/curl connects via gateway
   ↓
Internet works
```

### Commands
```
nslookup google.com -> name : , Address: 
dig google.com -> see ANSWER SECTION
```

### Why DNS  Not working ?
Internet not Notworking
website not opening
### TYPES DNS
1. Google DNS -> 8.8.8.8
2. Cloudflare -> 1.1.1.1
