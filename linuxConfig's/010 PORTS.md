Your system runs multiple things at once:
Browser
React app
SSH
Database
👉 How does the system know where to send data?
Ports.

| Port | Service   |
| ---- | --------- |
| 22   | SSH       |
| 80   | HTTP      |
| 443  | HTTPS     |
| 3000 | react/dev |
| 8080 | Backend   |
```bash
ss -tuln
```
127.0.0.1 -> u r system
0.0.0.0 -> All networks

### Want to know which app is running?
```
sudo lsof -i :80
sudo lsof -i :3306(port)
```
