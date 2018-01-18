Set up Google Cloud Web GUI  
Prepare a deploy virtual machine (VM), which will be used to manage the deployment  
Prepare Waffle server code and set up connection with git  

# Configure the new project and deploy  
1. Chose an environment you want to deploy to. The possible values are `dev`, `test`, `prod`. Here we will use `test` as example.  

***

2. Create a config file for `test` environment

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

***

3. Initialise google cloud SDK:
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

***

4. Set billing account for the new project

* Return to online Google cloud GUI

* Press on the project selector, then manage resources, refresh the page 

<span><img src="https://raw.githubusercontent.com/Gapminder/waffle-server/master/docs/images/04-deploy-02.png" height="100"></span>
<span><img src="https://raw.githubusercontent.com/Gapminder/waffle-server/master/docs/images/04-deploy-03.png" height="100"></span>

* Click on the new project umbrella-ws1-test (or whatever your project name was)

* Go to Menu > Billing and press [Link a billing account], press [SET ACCOUNT]

<img src="https://raw.githubusercontent.com/Gapminder/waffle-server/master/docs/images/04-deploy-04.png" height="200">

* You should now have 2 projects linked in your billing page

<img src="https://raw.githubusercontent.com/Gapminder/waffle-server/master/docs/images/04-deploy-05.png" height="300">

***

6. Enable the necessary APIs for your project 

* Go to Menu > APIs and services, then Library

* Check that the correct project name is displayed in the top bar.

* Search and enable the following APIs. Confirm “Enable billing” if needed. 

    - Container registry API
    - Google Kubernetes Engine API
    - Logging API (Stackdriver)
    - Google Compute Engine API (if not already)

* Give it a minute to spin up

***

7. Run the deploy script

Return to the terminal again

```
cd //home/$USER/waffle-server
npm run deploy:test
```

note: the deploy takes about 15 minutes, when it doesn’t crash  
note: if this deploy fails at some point and you need to do it again, you need to first clean up the mess (but don’t do it yet). You do that by running the "unpublish" script `VERSION=2.12.2 NODE_ENV=test npm run unpublish`. Here `test` is your environment name, version you can look up by running `cat package.json`

