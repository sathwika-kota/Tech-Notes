```bash
// deletes file in current folder
// rm ≠ uninstalling software
rm -f mariadb
```

```bash
// finds real binary location
which mariadb
```

```bash
// finds owning package links 
// tracing ownership
pacman -Qo /usr/bin/mariadb
```

```bash
//removes pacakge
sudo pacman -Rns mariadb-clients
```

```bash
//force delete
sudo rm -rf /var/lib/mysql
```

```bash
// force remove , breaks dependencies
sudo pacman -Rdd mariadb-clients
```

```bash
sudo pacman -S package_name     # install
sudo pacman -R package_name     # remove
pacman -Q package_name          # check installed
pacman -Ql package_name         # list files inside
pactree -r mariadb-clients      #which pacakges depend on it
```
