Securely redirecting traffic through another machine

#### Why is this useful
- Access a service that is blocked
- Access smtg running on another machine's localhost
- securely forward ports
### Local Port Forwarding
```
localhost:3000 (React app)

## Tunnel it
ssh -L 3000:localhost:3000 user@remote-ip (another cmp)
```

### Remote port forwarding
```
ssh -R 5000:localhost:3000 user@remote-ip
```
here localhost:5000 -> mine cmp

### Dynamic Port Forwarding(proxy)
```
ssh -D 8080 user@remote-ip
```
creates a SOCKS proxy
- Browsing through another network
- Bypassing restrictions
-L -> bring remote(local)
-D -> act as proxy
-R -> expose local(remote)

### ERROR
##### Port already in sick
##### Nothing loads
##### Connection refused
