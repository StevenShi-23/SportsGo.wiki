Welcome to the SportsGo wiki!

## On how to use GitHub:

### Pull from GitHub master branch
```bash
git pull origin master
```

### If need to overwrite local files:
```bash
git fetch --all
git reset --hard origin/master
```

### Commit and push your change on GitHub
```bash
git add .
git commit -a -m "YOUR MESSAGE HERE"
git push
```

### Revert git push
```bash
git push -f origin ID_of_the_good_Commit:branch_name
```

## On how to use android studio:
### if cannot load modules after pull:
delete the SportGo.iml files under the main project folder 