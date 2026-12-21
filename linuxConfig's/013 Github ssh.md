copy u r public ssh key
```
cat ~/.ssh/id_ed25519.pub
```
#### Add key to GitHub
go to github
- settings
- SSH and SSH key
- click New SSH key
- save
#### Test Connection
```
ssh -T git@github.com
```

Output:
```
Hi username! u've successfully authenticated...
```

1st message
```
Are you sure... (yes/No)?
type yes
```
#### Use SSH  instead of HTTPS
check your repo:
```
git remote -v
```

```
https://github.com/..
```

```
git remote set-url origin git@github.com:username/repo.git
```

### ERROR
##### - Permission denied(pubicKey)

      key not added to Github
      Wrong key

##### - still asking password

      repo still using HTTPS
