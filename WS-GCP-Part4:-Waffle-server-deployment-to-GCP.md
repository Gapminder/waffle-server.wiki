WARNING! This article may change without notice since both GCP and Waffle Server are in active development

This instruction will help you to deploy Waffle Server into Google Cloud  
Be sure you've followed the previous chapters:

- [WS GCP Part1: Getting started with Google Cloud Web GUI](https://github.com/Gapminder/waffle-server/wiki/WS-GCP-Part1:-Getting-started-with-Google-Cloud-Web-GUI) 
- [WS GCP Part2: Prepare a deploy virtual machine (VM)](https://github.com/Gapminder/waffle-server/wiki/WS-GCP-Part2:-Prepare-a-deploy-virtual-machine-(VM))
- [WS GCP Part3: Setting up WS repo and connection to Github](https://github.com/Gapminder/waffle-server/wiki/WS-GCP-Part3:-Setting-up-WS-repo-and-connection-to-Github)

<br><br>

## 1. Decide on an environment you want to deploy to.  
The possible values are `dev`, `test`, `prod`. Here we will use `test` as example.  

<br><br>

## 2. Create a config file for `test` environment

```sh
touch deployment/gcp_scripts/settings_gapminder_test.json
nano deployment/gcp_scripts/settings_gapminder_test.json
```

_note: here "test" in the end stands for environment and "gapminder" is hardcoded_

Paste the following config into the file and replace <PARAMETERS> as instructed:  

```JSON
{
  "BILLING_ACCOUNT": "<GO TO GOOGLE CLOUD GUI AND TAKE IT FROM BILLING>",
  "OWNER_ACCOUNT": "<ENTER YOUR GCLOUD ACCOUNT EMAIL>",
  "DEFAULT_PROJECT_NAME": "<ENTER PROJECT NAME WITHOUT ENVIRONMENT IN THE END, example: umbrella-ws1>",
  "REDIS_PORT": 6379,
  "MONGO_PORT": 27017,
  "MONGO_DB": "ws_ddf_test",
  "DEFAULT_USER_PASSWORD": "<ENTER PASSWORD YOU WILL LATER USE TO IMPORT DATASET, like 123456>",
  "PATH_TO_DDF_REPOSITORIES": "ddf",
  "NEW_RELIC_LICENSE_KEY": "",
  "LOGS_SYNC_DISABLED": true,
  "INFLUXDB_HOST": "http://waffle-server-monitoring.gapminderdev.org:8086",
  "INFLUXDB_DATABASE_NAME": "telegraf",
  "INFLUXDB_USER": "gapminderdev",
  "INFLUXDB_PASSWORD": ""
}
```
Exit and save the file (Ctrl + X, then Y, then Enter)

<br><br>

## 3. Initialise google cloud SDK:
```sh
gcloud init
```
_note: if you get permissions error, run `sudo chown -R $USER ~/.config/`_  

* Choose **Log in with a new account**. Confirm action: yes  

* You will be given a long URL. Copy it and paste it to browser  

* Pick your google account for Google Cloud, authenticate if required  

* Press ALLOW — give Google Cloud permissions for gcloud SDK  

* Copy the pass code  

* Paste it to the terminal, where it asks "Enter verification code"  

* Choose **Create a new project**

* Enter project name same as in config but with the environment `-test` in the end.

* Example: umbrella-ws1-test (compare with the example in the config JSON given above)

* Check that you have succeeded. Run `gcloud config list`

The result should contain your Google account used in GCP and your project name with `-test` in the end  

![](https://raw.githubusercontent.com/Gapminder/waffle-server/master/docs/images/04-deploy-01.png)

<br><br>

## 4. Set billing account for the new project

* Return to online Google cloud GUI

* Press on the project selector, then manage resources, refresh the page 

<span><img src="https://raw.githubusercontent.com/Gapminder/waffle-server/master/docs/images/04-deploy-02.png" height="100"></span>
<span><img src="https://raw.githubusercontent.com/Gapminder/waffle-server/master/docs/images/04-deploy-03.png" height="100"></span>

* Click on the new project umbrella-ws1-test (or whatever your project name was)

* Go to Menu > Billing and press [Link a billing account], press [SET ACCOUNT]

<img src="https://raw.githubusercontent.com/Gapminder/waffle-server/master/docs/images/04-deploy-04.png" height="200">

* You should now have 2 projects linked in your billing page

<img src="https://raw.githubusercontent.com/Gapminder/waffle-server/master/docs/images/04-deploy-05.png" height="300">

<br><br>

## 5. Enable the necessary APIs for your project 

* Go to Menu > APIs and services, then Library

* Check that the correct project name is displayed in the top bar.

* Search and enable the following APIs. Confirm “Enable billing” if needed. 

    - Container registry API
    - Google Kubernetes Engine API
    - Logging API (Stackdriver)
    - Google Compute Engine API (if not already)

* Give it a minute to spin up

<br><br>

## 6. Run the deploy script

Return to the terminal again

```
cd //home/$USER/waffle-server
npm run deploy:test
```

_note: the deploy takes about 15 minutes, when it doesn’t crash_  
_note: if this deploy fails at some point and you need to do it again, you need to first clean up the mess (but don’t do it yet). You do that by running the "unpublish" script `VERSION=2.12.2 NODE_ENV=test npm run unpublish`. Here `test` is your environment name, version you can look up by running `cat package.json`_  

**Troubleshooting**

* Some red lines are ok during deploy script  

* If no docker permission, run `sudo usermod -a -G docker $USER`, then `sudo reboot`, then run unpublish script, then try to deploy again. It is important to completely log out and log back in again or restart the system after usermod.

* If you get error after a command but then you run the same command from what you see in the terminal history and you get a nice response (see example below), then it’s a timing issue. Unpublish and try again.

![](https://raw.githubusercontent.com/Gapminder/waffle-server/master/docs/images/04-deploy-07.png)

* Deploy process may crash if the billing is not connected or if the APIs are not enabled. Check if you have properly done steps 5 and 6

<br><br>

## 7. Checking the deploy results

* The deploy should result in two IP-addresses: one for threshing machine (TM), one for load balancer (LB). Note them down!

```
RESULTS:
 TM: <TM EXTERNAL IP>
 LB: <LB EXTERNAL IP> 
```

_note: TM is used to import datasets and serve assets, like maps. LB is used to serve DDF data_

_note: Sometimes the deploy ends with null for LB address. In this case wait a minute after deploy has finished and execute the latest command from the log: `kubectl get service test-lb-2-12-2 --output=json`. The IP will be in one of the objects below_

* You can also find both addresses in Google Cloud web GUI: TM external ip is in Compute engine, at the instance with "tm" in it. LB external ip is in Kubernates engine —> Discovery and LB, under “Endpoints”

* To test if the machines are up, open both IP’s in new browser tabs:

`<TM EXTERNAL IP>`  
`<LB EXTERNAL IP>`

Expected result for each would be:

![](https://raw.githubusercontent.com/Gapminder/waffle-server/master/docs/images/05-check-reault-01.png)

If you have it, then you know the machines are up and running.

* A more elaborate test is the following. Go to these links:  

http://`<TM EXTERNAL IP>`/api/ddf/assets/my-dataset/assets/world-50m.json

http://`<LB EXTERNAL IP>`/api/ddf/ql/?_select_key@=concept;&value@=concept/_type;;&from=concepts&where_;&language=en&dataset=my-dataset

The expected response for each is the following:  
{"success":false,"message":"Dataset with given name was not found"}

This means WS is working, but the dataset you're looking for isn't imported. Proceed to installing a client ws-cli and uploading a dataset.