# remotes
show curent remotes
```bash
git remote -v
```
set remote origin url
```bash
git remote set-url origin https://xxx.xxx/xxx/xxx
```
get and set remote fetch settings
```bash
git config remote.origin.fetch "+refs/heads/*:refs/remotes/origin/*"
git config --get remote.origin.fetch
```
remove untracked
```bash
git add .
git stash save
git stash drop
```