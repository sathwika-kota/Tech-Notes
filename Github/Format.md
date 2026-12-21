```
git init
git add .
git commit
git remote add origin (ssh link)
git push
```

- Create repo on GitHub (empty)
```
go to => https://Github.com/new
give name -> Create
!Dont add README
```

in terminal git add .
- cd ~/my_new_project
- git init
- git add .
- git commit -m "Initial commit"
- git remote add origin git@github.com:YOUR_USERNAME/REPO_NAME.git
```
git remote add origin git@github.com:sathwika-kota/REPO_NAME.git
```
use this below only if origin exists i.e it changes https -> SSH
```
git remote set-url origin git@github.com:sathwika-kota/NewRefRepo.git
```
 - git branch -M main
 - git push -u origin main
used when posting other repo into urs 
 ```
 git remote set-url origin git@github.com:sathwika-kota/my-expenses-tracker.git
 ```