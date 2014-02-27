Crowdin synchronization is handled by our dear [SyliusBot](https://github.com/SyliusBot). This user has a [fork of Sylius](https://github.com/SyliusBot/Sylius). A branch called `translator-tools` exists on this fork. Its purpose is only to provide several scripts and commands ([CrowdinBundle](https://github.com/jjanvier/CrowdinBundle) is a dependency of this branch) to ease synchronization. 

### Settings
#### Fork SyliusBot/Sylius repository
```
git clone https://github.com/SyliusBot/Sylius.git /path/to/the/Sylius-Bot/fork/
cd /path/to/the/Sylius-Bot/fork/
git remote add upstream https://github.com/Sylius/Sylius.git
git checkout -b translator-tools origin/translator-tools
composer install
echo "crowdin_api_key: our_secret_key\ncrowdin_project_identifier: sylius" >> app/config/parameters.yml
echo "[user]\n\tname = SyliusBot\n\temail = contact@sylius.org" >> .git/config
```

#### Synchronize SyliusBot/Sylius:translator-tools with Sylius/Sylius:master
```
git checkout master
git fetch upstream
git merge upstream/master
git push origin master
git checkout translator-tools
git rebase master
git push origin translator-tools -f
```

### Update English files (from Github to Crowdin)
// TODO

### Import Crowdin translations (from Crowdin to Github)
Synchronize SyliusBot/Sylius:translator-tools with Sylius/Sylius:master. Then, launch the command to build the package, download and extract it :
```
php app/console crowdin:extract -p /path/to/the/Sylius-Bot/fork/ -c --header="# This file is part of the Sylius package.
# (c) Paweł Jędrzejewski

"
```

At this stage, all Crowdin are updated on your filesystem. Let's create a new branch and open a PR.
```
git add src/Sylius/Bundle/*/Resources/translations/*
git stash
git checkout master
git checkout -b feature/sync
git stash apply
git commit -m "Synchronize Crowdin translations" 
git push origin feature/sync
```

Now let's open a PR with the SyliusBot user ;)