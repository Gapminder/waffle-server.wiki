###Issue:
WS was responding with one country, though it was supposed to send all of them

Used request url: 
http://waffle-server.gapminderdev.org/api/graphs/stats/vizabi-tools?geo.cat=country,unstate&time=1800:2014&select=geo,time,child_mortality_rate_per1000,gdp_p_cap_const_ppp2011_dollar,population

###Issue root cause:
Query request to the mongodb was mutated with every single http request that contained `geo` param, hence query was persisted across requests
and produced inappropriate results.

It was hard to understand what was going on and how to reproduce the issue.

###Actions that were done in order to resolve the issue:

1. Was found that local environment tools that are used in the project have outdated versions.
All the tools were updated in order to match the versions on the target env, where issue existed.
**It appears that this action had no effect on the issue.**

2. Logs were implemented in order to detect data flow of the request and a way response was generating.
**This helped narrowing down the issue to the `route -> mongodb` communicaton **

3. Query profiling was enabled on mongo in order to see what kind of query came to mongo.
**This helped to detect that inappropriate query was coming to mongo - query was containing `geo` param even though it was not given**
**And this `geo` param was persisted from the previous query where it was given. It allowed to reproduce the issue locally**

4. Previous step allowed to assume the issue was in making mongo query object on the WS itself.
**After debugging session it was found that mongo query object was not creating with every http request but rather mutating previous one and preserved across multiple http requests.** 

###Takeaways:
1. Have solid detailed logging for critical places of input requests and results that can be enabled and disabled on any environment.
2. Have tests for the functionality implemented (at least critical parts).
3. Keep local environment up to date and in sync with target env in order to not spend time on reproducing target env locally.
