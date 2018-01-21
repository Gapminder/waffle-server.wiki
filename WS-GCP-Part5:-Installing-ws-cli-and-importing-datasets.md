WARNING! This article may change without notice since both GCP and Waffle Server are in active development

This instruction will help you to install a client to manage datasets in Waffle server and import one. If you don't yet have Waffle server up and running, make sure you've followed the previous parts

- [WS GCP Part1: Getting started with Google Cloud Web GUI](https://github.com/Gapminder/waffle-server/wiki/WS-GCP-Part1:-Getting-started-with-Google-Cloud-Web-GUI) 
- [WS GCP Part2: Prepare a deploy virtual machine (VM)](https://github.com/Gapminder/waffle-server/wiki/WS-GCP-Part2:-Prepare-a-deploy-virtual-machine-(VM))
- [WS GCP Part3: Setting up WS repo and connection to Github](https://github.com/Gapminder/waffle-server/wiki/WS-GCP-Part3:-Setting-up-WS-repo-and-connection-to-Github)
- [WS GCP Part4: Waffle server deployment to GCP](https://github.com/Gapminder/waffle-server/wiki/WS-GCP-Part4:-Waffle-server-deployment-to-GCP)

<br><br>

## 1. Install a WS client CLI

```sh
npm install -g waffle-server-import-cli
```

If get permissions denied, modify permissions of the critical folders and try installing again

```sh
sudo chmod -R 777 /usr/lib/node_modules 
sudo chmod 775 /usr/bin
```

Start ws-cli:

```
ws-cli
```

<br><br>

## 2. Log in to your WS instance from the client

* Pick an option "Add new endpoint" — it has to be in a form like `http://35.197.234.86`, with http possibly https in the front and no slash in the end. [<TM EXTERNAL IP>](https://github.com/Gapminder/waffle-server/wiki/WS-GCP-Part4:-Waffle-server-deployment-to-GCP#7-checking-the-deploy-results) of the WS installation is used, or alternatively, a DNS name, pointing to that IP via Cloudflare or such

* Pick option "Select from the List", chose the one you've entered in the above step, enter login dev@gapminder.org (hardcoded by now) and password (you have specified this password in WS configs before deploy. See [here](https://github.com/Gapminder/waffle-server/wiki/WS-GCP-Part4:-Waffle-server-deployment-to-GCP#2-create-a-config-file-for-test-environment))

<br><br>

## 3. Register and import a repository

* Once you're in, pick option "Register repository" and enter it from Github page, where you have "Cloning over SSH". Example: `git@github.com:open-numbers/ddf--gapminder--systema_globalis.git`, for [this repo](https://github.com/open-numbers/ddf--gapminder--systema_globalis). Registering repositories results just in a local list, kept for convenience. This way you can import the exact same repo to many WS endpoints without the need to get its name from Github every time. 

_note: you can chose to import a specific branch of your dataset on Github by adding `#branch-name` in the end. Example: `git@github.com:open-numbers/ddf--gapminder--systema_globalis.git#develop`. By default it's master but you can also specify `#master` explicitly_

* Pick an option "Import DataSet". Select the repository you registered above

* Choose “public”. On working with private repositories read [here](https://github.com/Gapminder/waffle-server/wiki/Working-with-private-repos) 

* Choose the latest commit (press arrow up twice)

* Watch the validation and import process

_note: if error appears check that you’ve added this computer’s SSH as well as waffle server’s SSH keys to a Github account, which has access to the desired dataset_

* Once the dataset is imported, move on to performing queries to see how it works