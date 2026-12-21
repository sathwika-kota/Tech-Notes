smater + faster
copies only differences
```
rsync [options] source destination
```

### Copy file(basic)
```
rsync file.txt /tmp/
```

### Copy folder(Most Important)
```
rsync -av myfolder/ /tmp/myfolder/
```
 -a => archive(keeps permissions , structure)
 -v => verbose(shows progress)

#### Use rsync over SSH
```
rsync -av file.txt user@192.168.1.5:/home/user/
```

#### Download from remote
```
rsync -av user@192.168.1.5:/home/user/file.txt
```

#### Sync
```
rsync -av myproject/ user@server:/home/user/myproject/
```
- only changed files transfer
- Super fast
#### Delete
```
rsync -av --delete myfolder/ /backup/
```

