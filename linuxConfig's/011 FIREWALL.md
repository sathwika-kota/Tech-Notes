IP = u r house address
ports = door
firewall = security guard at the door
firewall decides : 
Allow or Block

=> if firewall blocks it u cannot access it.
```bash
sudo ufw status -> check if firewall exists
sudo pacman -S ufw

sudo systemctl enable ufw
sudo systemctl start ufw

sudo ufw allow 80 //open a port
sudo ufw deny 3306 // block a port

```

reality :

```
ss -tuln -> shows port
service + Firewall BOTH must allow
```

### Real-world scenarios

#### Case 1: Works locally, not on phone
App running on 127.0.0.1
OR firewall blocking

#### Case 2: “Connection timed out”
👉 Usually firewall blocking

#### Case 3: “Connection refused”
👉 No service running

```
1. IP → Who am I
2. Route → Where to send
3. DNS → Find others
4. Port → Which service
5. Firewall → Allow or block
```

