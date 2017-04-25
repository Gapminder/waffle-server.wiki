![waffle-server bird's eye view](https://lh3.googleusercontent.com/Y3Gj67H5_61wLWRF9i7Shwf1t-iwF17Gnf8X2deC4On4muhX2KrRwaEtbRROEsGRs56Sop_1_CDg44I=w1784-h843-rw)

At the schema above we have multiple elements that collaborate with each other. Let's have a look at them a bit more closely:

### AWS:ECS:Cluster

Waffle Server gets deployed in AWS infrastructure and uses for that such services as: [CloudFormation](https://aws.amazon.com/cloudformation/), [ECS](https://aws.amazon.com/ecs/).

So right after deployment we have following entities in AWS:

- [HAProxy](http://www.haproxy.org/) - is a load balance which is responsible for distributing requests among Waffle Servers. 

- ***Load Balancing Group of Waffle Server* machines** - this group process DDFQL requests and produces WS-JSON as a response.

- **Waffle Server Thrashing Machine** - this machine has 2 main responsibilities:

  - This is the only machine to which WS-CLI talks, hence all dataset imports, incremental updates and dataset configuration get executed in here.
  - This machine warms up Redis cache by executing 500 latest DDFQL requests sent to machines from ***Load Balancing Group***.

  It is worth noting that this machine DOESN'T execute DDFQL requests from the users.

  Thrashing machine shares databases with WS instances from load balancing group.

  Thrashing machine talks to *github.com* in order to *clone/pull* datasets that are supposed to be *imported/updated*.

- **Redis** (provided by [ElasticCache](https://aws.amazon.com/elasticache/)) - this is our cache store and all DDFQL requests with their responses get cached by it.


### [Cloudflare](https://www.cloudflare.com/)

Is a proxy that provides  [DDoS protection](https://www.cloudflare.com/ddos/), SSL, CDN, Caching, DNS. Among other things with a help of Cloudflare we have **Zero Downtime Deployment** and **Green-Blue deployment**: all we need to do is to deploy new version of the WS, test it and switch green (prod) and blue (RC) instances by changing IPs in Cloudflare's interface. It is vital part of WS ecosystem.

All the requests to both: Waffle Server Load Balancer and Waffle Server Thrashing machine come through Cloudflare.



### [MongoDB Cloud Manager](https://www.mongodb.com/cloud/cloud-manager)

As it is clear from the name it is mongodb manager. And it's main responsibility is to provide convenient service and UI for monitoring and managing mongo instances: standalone and in replicas. This gives us ability to maintain mongo without pain (upgrade to new versions, do backups, watch after logs, checking db health etc.). Cloud Manager is deployed by us in AWS.



### [github.com](https://github.com)

This is the source of datasets and their changes for Waffle Server.



### [Tools Page](https://github.com/Gapminder/ng2-tools-page)

This is the main WS client and it talks (using DDFQL) to WS via [vizabi-ws-reader](https://github.com/vizabi/vizabi-ws-reader).



### [WS-CLI](https://github.com/Gapminder/waffle-server-import-cli)

This is command line utility that gives ability to manage datasets and their updates in WS.

WS-CLI among other things validates a dataset before imports and updates.

In order to update dataset we need to generate a diff between current it's state and the previous one. Diff gets generated on WS side but WS uses API from WS-CLI in order to generate it. WS-CLI uses [git-csv-diff](https://github.com/VS-work/git-csv-diff) module in order to provide diff generation functionality. [git-csv-diff](https://github.com/VS-work/git-csv-diff)  uses [DAFF spec](https://paulfitz.github.io/daff/) for generating and parsing Diff between 2 csv files.

