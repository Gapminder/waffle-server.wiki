<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**

- [Try the latest stable version of software](#try-the-latest-stable-version-of-software)
  - [Nodejs (runtime development environment)](#nodejs-runtime-environment-for-developing)
  - [Npm (package manager)](#npm-package-manager)
  - [Redis (server, db)](#redis-server-db)
  - [MongoDB (db)](#mongodb-db)
  - [Git (version control system)](#git-version-control-system)
  - [New Relic license key (optional)](#the-license-key-for-new-relic-optional)
- [Common Errors](#common-errors)
  - [Authentication failed during git cloning process](#authentication-failed-during-git-cloning-process)
  - [Cannot find module](#cannot-find-module)
  - [Not starting without New Relic license key](#not-starting-without-new-relic-license-key)
  - [Listen EADDRINUSE ::: `<port>`](#listen-eaddrinuse--port)
  - [Redis connection to `<host>:<port>` failed](#redis-connection-to-hostport-failed)
  - [MongoDB](#mongodb)
  - [DEFAULT_USER_PASSWORD was not provided](#default_user_password-was-not-provided)
  - [`Waffle Server` hangs on `Import/Update dataset` process](#waffle-server-hangs-on-importupdate-dataset-process)
  - [WS has failed on AWS](#ws-has-failed-on-aws)
  - [Other](#other)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

*Many common problems can be solved with one of these steps:*

## Make sure that the latest versions of software, required by Waffle Server are installed

### Nodejs (runtime development environment)

Node 6.9.x is supported. Don't use unstable versions.
Installation/Updating/Upgrading processes can be found [here](https://nodejs.org/en/download/).

### Npm (package manager)

Node 3.10.x is supported. Don't use unstable versions.
Installation/Updating/Upgrading processes can be found [here](https://nodejs.org/en/download/).

### Redis (server, db)

Redis server 3.2.x is supported.
Installation/Updating/Upgrading processes can be found [here](https://redis.io/download).

### MongoDB (db)

MongoDB server 3.4.x is supported.
Installation/Updating/Upgrading processes can be found [here](https://www.mongodb.com/download-center).

### Git (version control system)

Only git version 2.7.4 is supported.
Installation/Updating/Upgrading processes can be found [here](https://git-scm.com/downloads).

### New Relic license key (optional)

If you want to get an application performance monitoring statistics, please,
generate license key according to the [detailed instruction](https://docs.newrelic.com/docs/accounts-partnerships/accounts/account-setup/license-key) and use
it as value for environment variable in your `Waffle Server` setup.

**Important:** New Relic key should be generated inside `waffle-server` folder.
The file name of the license key must be `dev`.

------

## Common Errors

### Authentication failed during git cloning process

```
remote: Invalid username or password.
fatal: Authentication failed for '***************'
```

*Solution:*

Generate and add ssh key to the repo. Detailed procedure is described [here](https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/) and [here](https://help.github.com/articles/adding-a-new-ssh-key-to-your-github-account).

### Cannot find module

```
Error: Cannot find module '<module name>'
    at Function.Module._resolveFilename (module.js:469:15)
    at Function.Module._load (module.js:417:25)
    at Module.require (module.js:497:17)
    at require (internal/module.js:20:19)
    at Object.<anonymous> (./waffle-server/server.js:2:1)
    at Module._compile (module.js:570:32)
    at Object.Module._extensions..js (module.js:579:10)
    at Module.load (module.js:487:32)
    at tryModuleLoad (module.js:446:12)
    at Function.Module._load (module.js:438:3)
```

*Solution:*

Inside repo directory (e.g. `waffle-server`) run

```
npm i
```

### Not starting without New Relic license key

```
New Relic for Node.js halted startup due to an error:
Error: Not starting without license key!
```

*Solution:*

You should create an [environment variable](https://en.wikipedia.org/wiki/Environment_variable) named `NEWRELIC_KEY`:

```
export NEWRELIC_KEY="**********************"
```

Please, note, that variable should exist at the moment of Waffle Server start. Its value can be obtained from New Relic website.
If you are not interested in Waffle Server performance statistics - just leave this error as is - it won't affect Waffle Server stability in any way.

### Listen EADDRINUSE ::: `<port>`

```
Error: listen EADDRINUSE :::8081
        at Object.exports._errnoException (util.js:1022:11)
        at exports._exceptionWithHostPort (util.js:1045:20)
        at Server._listen2 (net.js:1259:14)
        at Server.wrappedListen2 [as _listen2] (./waffle-server/node_modules/newrelic/lib/instrumentation/core/net.js:16:46)
        at listen (net.js:1295:10)
        at Server.listen (net.js:1391:5)
        at EventEmitter.listen (./waffle-server/node_modules/express/lib/application.js:617:24)
        at Object.<anonymous> (./waffle-server/server.ts:31:5)
        at Module._compile (module.js:570:32)
        at Module.m._compile (./waffle-server/node_modules/ts-node/src/index.ts:406:23)
        at Module._extensions..js (module.js:579:10)
        at Object.require.extensions.(anonymous function) [as .ts] (./waffle-server/node_modules/ts-node/src/index.ts:409:12)
        at Module.load (module.js:487:32)
        at tryModuleLoad (module.js:446:12)
        at Function.Module._load (module.js:438:3)
        at Function.Module.runMain (module.js:604:10)
```

It means if there is already `Waffle Server` instance running, close/kill it and try again.
If you're new to terminal commands, you can read on how to kill any [process](https://en.wikipedia.org/wiki/Process_(computing)) on your OS  [here](https://en.wikipedia.org/wiki/Kill_(command))

### Redis connection to `<host>:<port>` failed

```
Redis connection to <host>:<port> failed - connect ECONNREFUSED <host>:<port>
```

It means you didn't run Redis-server service. Read on how to run it on your OS [here](https://redis.io) and [here](https://en.wikipedia.org/wiki/Operating_system_service_management)

### MongoDB

```
db connect error { MongoError: failed to connect to server [<host>:<port>] on first connect
    at Pool.<anonymous> (./waffle-server/node_modules/mongodb-core/lib/topologies/server.js:326:35)
    at emitOne (events.js:96:13)
    at Pool.emit (events.js:188:7)
    at Connection.<anonymous> (./waffle-server/node_modules/mongodb-core/lib/connection/pool.js:272:12)
    at Connection.g (events.js:291:16)
    at emitTwo (events.js:106:13)
    at Connection.emit (events.js:191:7)
    at Socket.<anonymous> (./waffle-server/node_modules/mongodb-core/lib/connection/connection.js:175:49)
    at Socket.g (events.js:291:16)
    at emitOne (events.js:96:13)
    at Socket.emit (events.js:188:7)
    at emitErrorNT (net.js:1278:8)
    at _combinedTickCallback (internal/process/next_tick.js:74:11)
    at process._tickDomainCallback [as _tickCallback] (internal/process/next_tick.js:122:9)
  name: 'MongoError',
  message: 'failed to connect to server [localhost:27017] on first connect' }

```

It means you didn't run MongoDB service. Read on how to run it on your OS [here](https://docs.mongodb.com/manual/tutorial/manage-mongodb-processes/) and [here](https://en.wikipedia.org/wiki/Operating_system_service_management)


### DEFAULT_USER_PASSWORD was not provided

```
DEFAULT_USER_PASSWORD was not provided
```

*Solution:*

Add to your local [environment variables](https://en.wikipedia.org/wiki/Environment_variable) new variable DEFAULT_USER_PASSWORD with value.
It should look as follows:

```
export DEFAULT_USER_PASSWORD="ENTER_YOUR_NEW_PASSWORD_HERE"
```

### `Waffle Server` hangs on `Import/Update dataset` process

Currently, you can import/update dataset only via [CLI tool](https://github.com/Gapminder/waffle-server-import-cli). If import or update processes
takes much more time than total approximate time, then perform following steps:

1. Restart `CLI tool` (close the CLI tool and run it again, using correct credentials).
1. Try to [check state](https://github.com/Gapminder/waffle-server-import-cli#13-check-state) of import/update process for certain dataset/version.
1. Try to [rollback](https://github.com/Gapminder/waffle-server-import-cli#11-rollback-transaction) if the last version of dataset was corrupted.

### WS has failed on AWS
In order to restart the WS you need to access AWS console (EC2 instances), find there a machine with a name that follows next pattern - `${DEVSTACKNAME}-wsNode` and terminate it (right-click on the node and choose in the menu). In couple minutes new machine will be restarted by the cluster. *Important*: you should know the ${DEVSTACKNAME} in order to accomplish this. By convention, all the dev stack names start with a `wsdevstack`.

### Other

* Some strange issues can be resolved by simply running `npm cache clean` and trying again.
* If you are having trouble with `npm install`, use the `-verbose` option to have a more detailed error log.
* In case you've got an old dataset version instead of a new one, try to clean Redis cache `redis-cli FLUSHALL && redis-cli FLUSHDB`

See <https://github.com/Gapminder/waffle-server/issues> for more information about unusual problems.