Currently, Waffle Server (WS) does not support all the features described in [DDF spec](https://docs.google.com/document/d/1wQ9hp3OoLKE3oor2TtSxXx4QMkEqEtoEYDfzQASfA6E)

So it will be easy to describe what kind of features WS cannot infer from DDF dataset. They are following:

- Only __entities__ can be used as __dimensions__ in datapoints
- WS does not support [variables](https://docs.google.com/document/d/1olFm-XXjWxQ4LrTCfM42an6LbjbIgnt__V1DZxSmnuQ/edit#heading=h.em28ue3m1srg) in __schema queries__ ([another piece of info on topic](https://docs.google.com/document/d/1olFm-XXjWxQ4LrTCfM42an6LbjbIgnt__V1DZxSmnuQ/edit#heading=h.8xuxbz14b6wn))
- WS does not support [aliases](https://docs.google.com/document/d/1olFm-XXjWxQ4LrTCfM42an6LbjbIgnt__V1DZxSmnuQ/edit#heading=h.le7xcq9yoz4g) in __schema queries__
- WS only supports [functions](https://docs.google.com/document/d/1olFm-XXjWxQ4LrTCfM42an6LbjbIgnt__V1DZxSmnuQ/edit#heading=h.ommbp1rse4zb) on __value__ and does not on __key__ in __schema queries__
- WS does not support DDFQL [shortcuts](https://docs.google.com/document/d/1olFm-XXjWxQ4LrTCfM42an6LbjbIgnt__V1DZxSmnuQ/edit#heading=h.t6ch4dfs58sm)
- Applying huge incremental update is a bad idea. It would be better to reimport desired dataset/commit, due to contravening with conception of incremental update (small pieces of changes)
- Key columns for Concepts/Entities (concept_type, domain, is--) should be changed only when we reimport dataset. Don't consider on the incremental update. As a temporary solution, you could change the name of the columns everywhere you need. During the incremental update process, only those lines are counted which had been changed in a commit on the GitHub.
- Neither Concept nor Entity could have the same names (due to DDFQL reason)
- `select.key` should consist only concepts from different Domains
- WS does not support measure filter applying for the row (more info: https://github.com/Gapminder/waffle-server/issues/588)