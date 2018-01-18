WARNING! This article may change without notice since both GCP and Waffle Server are in active development

This instruction explains how to create SSH keys for Waffle Server and register them in Github. This is needed, because WS has to fetch data repos from Github, both private and public ones. The operations below are to be performed on what we call a `deploy VM` — a machine with all the environment needed to manage GCP waffle server.

See previous chapters:

- [WS GCP Part1: Getting started with Google Cloud Web GUI](https://github.com/Gapminder/waffle-server/wiki/WS-GCP-Part1:-Getting-started-with-Google-Cloud-Web-GUI) 
- [WS GCP Part2: Prepare a deploy virtual machine (VM)](https://github.com/Gapminder/waffle-server/wiki/WS-GCP-Part2:-Prepare-a-deploy-virtual-machine-(VM))

<br><br>

## 1. Create a pair of ssh keys following the commands below [(more info)](https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/)

* Generate a key pair (replace the email with your google cloud account email)

```sh
ssh-keygen -t rsa -b 4096 -C "deploy@umbrella.com"
```

* Enter a file in which to save the key (id_rsa): [Press enter]

* You can leave passphrase empty: [Press enter twice]

* Add the generated result to your local SSH key agent and print the public key:

```
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_rsa
cat ~/.ssh/id_rsa.pub
```

![](https://raw.githubusercontent.com/Gapminder/waffle-server/master/docs/images/03-prepare-ws-and-git-01.png)

<br><br>

## 2. Copy the public key and add to your github.com account

* Log into your github: for real deployments we advise having a dedicated corporate account, like we have gapminder-deploy) 

_note: for obvious reasons this Github account should be given access to the data repos_

* Go to github.com 

* Open account settings

![](https://raw.githubusercontent.com/Gapminder/waffle-server/master/docs/images/03-prepare-ws-and-git-02.png)

* SSH and GPG keys

* Press [New SSH Key]

* Write a title, something like "WS deploy from Google Cloud"

* Paste the SSH key from the Google Cloud window to the SSH key text field

* Press [Add SSH key]

* Enter your password if you're prompted

* See the result:

![](https://raw.githubusercontent.com/Gapminder/waffle-server/master/docs/images/03-prepare-ws-and-git-03.png)

<br><br>

## 3. Clone waffle server

* Go back to the deploy VM command line

```
cd //home/$USER
git clone git@github.com:Gapminder/waffle-server.git
```

* Confirm adding github.com: type yes, hit enter

* Switch to a magic branch, pull the latest changes and install dependencies

```
cd waffle-server
git checkout ws-autodeploy-with-mongo
git pull
npm install 
```

_note: if kerberos error occurs during npm install (Error: make failed), run npm install again_

<br><br>

## 4. Give the ssh deploy key pair to waffle server

```
cp ~/.ssh/id_rsa //home/$USER/waffle-server/dev
cp ~/.ssh/id_rsa.pub //home/$USER/waffle-server/dev.pub
```

<br><br>

Next chapter: [WS GCP Part4: Waffle server deployment to GCP](https://github.com/Gapminder/waffle-server/wiki/WS-GCP-Part4:-Waffle-server-deployment-to-GCP)