#### List of available tools inside docker images

- [Htop](http://hisham.hm/htop/)
- Net-tools
  example of usage:   ddw
- [Nano](https://www.nano-editor.org/)
- [Lsof](https://en.wikipedia.org/wiki/Lsof)
- Df, Du

** Production SETTINGS file example **

```bash
export AWS_ACCESS_KEY_ID=AAAAAAAAAAAAAAAAAAAA
export AWS_SECRET_ACCESS_KEY=AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA
export NEWRELIC_KEY="BBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBB"
export AWS_SSH_KEY_NAME="john_doe_gapminder"

export AWS_DEFAULT_REGION="eu-west-1"

export HAPROXY_ECR_NAME="ws-prod-hp-ecr"
export NODE_ECR_NAME="ws-prod-ecr"
export STACK_NAME="wsprodstack"

export REDIS_INSTANCE_TYPE="cache.m4.large"

export MIN_CLUSTER_INSTANCES=3
export MAX_CLUSTER_INSTANCES=10

export MONGODB_URL="mongodb://user:pass@gapminder.org:27000/waffle_server"
export DEFAULT_USER_PASSWORD=YAHOOO

export NODE_ENV="production"
```