# Waffle Server API

In this chapter wherever you'll stumbled upon notation that looks like that `${SOME_TEXT}` - it means that this is a placeholder and its real value should be either set by user or WS itself.

## [DDFQL](https://docs.google.com/document/d/1olFm-XXjWxQ4LrTCfM42an6LbjbIgnt__V1DZxSmnuQ/edit#)

- GET `/api/ddf/ql?${DDFQL_QUERY_IN_URLON}`

Inside of DDFQL_QUERY_IN_URLON you can specify format in which you want to get a response. By default `wsJson` is used.
Available formats:
 1. `wsJson`
 1. `csv`

Response comes in `wsJson` format

```json

{
  "headers": ["header1", "header2", "header3", "..."],
  "rows": [
    ["hader1Value1", "hader2Value1", "hader3Value1", "..."],
    ["hader1Value2", "hader2Value2", "hader3Value2", "..."],
    ["hader1Value3", "hader2Value3", "hader3Value3", "..."],
    "..."
  ]
}

```
You can extend DDFQL query with following properties: 
 1. `dataset` - takes value of dataset name that should be queried. Example: `open-numbers/ddf--gapminder--systema_globalis#stage`. Where:
       - `open-numbers` is github account name
       - `ddf--gapminder--systema_globalis` - repo name
       - `#stage` is a branch name (though it is optional and by default `master` branch is considered). 
 1. `version` - takes value of dataset repository commit. This commit can be chosen only if dataset was imported at this commit or updated to this commit.
 1. `format` - takes values described above (`wsJson`, `csv`)

Dataset and version choosing algorithm:
 - If no `dataset` nor `version` were given - then `default` dataset with according version will be used for data serving
 - If only `dataset` was given - then latest successfully applied version of this dataset will be used
 - If only `version` was given - then `dataset` will be inferred by this `version` and used for querying.
 - If `dataset` and `version` were given - then they will be used for query execution.
 - If `dataset` or `version` given were not found then error is generated with message explaining it.

Only successfully applied versions can be queried.

Every successful request will be stored for the future WS warmup. But it is not enough for it to be successful in order to be saved for warmup. Apart from that it:
  - should not have `dataset` property in DDFQL query
  - should not have `version` property in DDFQL query
  - should not have `format` property in DDFQL query

------

- GET `/api/ddf/ql?$query={DDFQL_QUERY_IN_ENCODED_JSON}`

Response is the same as in `/api/ddf/ql?${DDFQL_QUERY_IN_URLON}`

------

- POST `/api/ddf/ql` 

As a body for this post request - DDFQL should be sent with `Content-Type` set as `application/json`

Response is the same as in `/api/ddf/ql?${DDFQL_QUERY_IN_URLON}`

## Waffle Server Import CLI

- POST `/api/ddf/cli/authenticate`

In the request body following parameters should be present
  - email
  - password

In case of the successful request following response will be sent:

```json
{
  "success": true,
  "data": {
    "token": "${TOKEN_VALUE}"
  }
}
```

In case of the unsuccessful request following response will be sent:

```json
{
  "success": false,
  "error": "${ERROR_MESSAGE}"
}
```

-------
- GET `/api/ddf/cli/prestored-queries?waffle-server-token=${AUTH_TOKEN}`

Returns 