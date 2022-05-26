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

# Reverse git merge
```
git reset --merge HEAD~1
```