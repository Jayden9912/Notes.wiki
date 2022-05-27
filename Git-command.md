# Push changes to github
1. Add untracked file(optional)
```
git add .
```

2. Push changes to origin server
```
git commit -m [your_message]
```

3. Update local repo and push to remote repo
```
git pull origin feature-branch
git push origin feature-branch
```

# Reverse git merge (not sure of the hash from the last merge)
```
git reset --merge HEAD~1
```
*using --hard instead of --merge will remove any uncommitted changes.

# Reverse git merge (know the hash from the last merge)
```
git reset --merge previous-commit
```
*using --hard instead of --merge will remove any uncommitted changes.

# Check the hash for every commit by checking the log
```
git log
```
or
```
git reflog
```