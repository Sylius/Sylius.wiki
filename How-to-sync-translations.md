## Settings
### Fork SyliusBot/Sylius repository


### Sync SyliusBot/Sylius:translator-tools with Sylius/Sylius:master
```
git checkout master
git fetch upstream
git merge upstream/master
git push origin master
git checkout translator-tools
git rebase master
git checkout translator-tools -f
```

## Update English files (from Github to Crowdin)

## Import Crowdin translations (from Crowdin to Github)
`php app/console translations:crowdin:extract -p /path/to/the/Sylius-Bot/fork/`

At this stage, all Crowdin are updated on your filesystem. Now let's create a new branch and open a PR.
