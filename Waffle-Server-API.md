# Waffle Server API

In this chapter wherever you'll stumble upon notation that looks like `${SOME_TEXT}` - it means that this is a placeholder and its real value should be either set by the user or WS itself.

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [DDFQL](#ddfql)
  - [**GET** `/api/ddf/ql?${DDFQL_QUERY_IN_URLON}`](#get-apiddfqlddfql_query_in_urlon)
  - [**GET** `/api/ddf/ql?$query={DDFQL_QUERY_IN_ENCODED_JSON}`](#get-apiddfqlqueryddfql_query_in_encoded_json)
  - [**POST** `/api/ddf/ql`](#post-apiddfql)
- [Waffle Server Import CLI](#waffle-server-import-cli)
  - [**POST** `/api/ddf/cli/authenticate`](#post-apiddfcliauthenticate)
  - [**GET** `/api/ddf/cli/prestored-queries?waffle-server-token=${AUTH_TOKEN}`](#get-apiddfcliprestored-querieswaffle-server-tokenauth_token)
  - [**GET** `/api/ddf/cli/git-commits-list?waffle-server-token=${AUTH_TOKEN}`](#get-apiddfcligit-commits-listwaffle-server-tokenauth_token)
  - [**GET** `/api/ddf/cli/commit-of-latest-dataset-version?waffle-server-token=${AUTH_TOKEN}`](#get-apiddfclicommit-of-latest-dataset-versionwaffle-server-tokenauth_token)
  - [**GET** `/api/ddf/cli/transactions/latest/status?waffle-server-token=${AUTH_TOKEN}`](#get-apiddfclitransactionslateststatuswaffle-server-tokenauth_token)
  - [**GET** `/api/ddf/cli/datasets/private?waffle-server-token=${AUTH_TOKEN}`](#get-apiddfclidatasetsprivatewaffle-server-tokenauth_token)
  - [**GET** `/api/ddf/cli/datasets/removable?waffle-server-token=${AUTH_TOKEN}`](#get-apiddfclidatasetsremovablewaffle-server-tokenauth_token)
  - [**GET** `/api/ddf/cli/datasets/inProgress?waffle-server-token=${AUTH_TOKEN}`](#get-apiddfclidatasetsinprogresswaffle-server-tokenauth_token)
  - [**GET** `/api/ddf/cli/datasets/removalStatus?waffle-server-token=${AUTH_TOKEN}`](#get-apiddfclidatasetsremovalstatuswaffle-server-tokenauth_token)
  - [**POST** `/api/ddf/cli/update-incremental?waffle-server-token=${AUTH_TOKEN}`](#post-apiddfcliupdate-incrementalwaffle-server-tokenauth_token)
  - [**POST** `/api/ddf/cli/import-dataset?waffle-server-token=${AUTH_TOKEN}`](#post-apiddfcliimport-datasetwaffle-server-tokenauth_token)
  - [**POST** `/api/ddf/cli/remove-dataset?waffle-server-token=${AUTH_TOKEN}`](#post-apiddfcliremove-datasetwaffle-server-tokenauth_token)
  - [**POST** `/api/ddf/cli/transactions/latest/rollback?waffle-server-token=${AUTH_TOKEN}`](#post-apiddfclitransactionslatestrollbackwaffle-server-tokenauth_token)
  - [**POST** `/api/ddf/cli/datasets/default?waffle-server-token=${AUTH_TOKEN}`](#post-apiddfclidatasetsdefaultwaffle-server-tokenauth_token)
  - [**POST** `/api/ddf/cli/datasets/accessToken?waffle-server-token=${AUTH_TOKEN}`](#post-apiddfclidatasetsaccesstokenwaffle-server-tokenauth_token)
  - [**POST** `/api/ddf/cli/cache/clean?waffle-server-token=${AUTH_TOKEN}`](#post-apiddfclicachecleanwaffle-server-tokenauth_token)
- [Gapminder Vizabi](#gapminder-vizabi)
  - [**GET** `/api/vizabi/mc_precomputed_shapes.json`](#get-apivizabimc_precomputed_shapesjson)
  - [**GET** `/api/vizabi/world-50m.json`](#get-apivizabiworld-50mjson)
- [Development Waffle Server API](#development-waffle-server-api)
  - [**POST** `/api/development/populate-documents`](#post-apidevelopmentpopulate-documents)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->


### [DDFQL](https://docs.google.com/document/d/1olFm-XXjWxQ4LrTCfM42an6LbjbIgnt__V1DZxSmnuQ/edit#)

#### **GET** `/api/ddf/ql?${DDFQL_QUERY_IN_URLON}`

Inside of DDFQL_QUERY_IN_URLON, you can specify the format in which you want to get a response. By default `wsJson` is used.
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
 1. `dataset` - takes a value of dataset name that should be queried. Example: `open-numbers/ddf--gapminder--systema_globalis#stage`. Where:
       - `open-numbers` is GitHub account name;
       - `ddf--gapminder--systema_globalis` - repo name;
       - `#stage` is a branch name (though it is optional and by default `master` branch is considered).
 1. `version` - takes a value of dataset repository commit. This commit can be chosen only if the dataset was imported at this commit or updated to this commit.
 1. `format` - takes values described above (`wsJson`, `csv`)

Dataset and version choosing algorithm:
 - If no `dataset` nor `version` were given - then `default` dataset with according version will be used for data serving;
 - If only `dataset` was given - then latest successfully applied version of this dataset will be used;
 - If only `version` was given - then `dataset` will be inferred by this `version` and used for querying;
 - If `dataset` and `version` were given - then they will be used for query execution;
 - If `dataset` or `version` sent by the user were not found then error is generated with message explaining it;

Only successfully applied versions can be queried.

Every successful request will be stored for the future WS warmup. But it is not enough for it to be successful in order to be saved for warmup. Apart from that it:
  - should not have `dataset` property in DDFQL query;
  - should not have `version` property in DDFQL query;
  - should not have `format` property in DDFQL query;

------

#### **GET** `/api/ddf/ql?$query={DDFQL_QUERY_IN_ENCODED_JSON}`

Response is the same as in `/api/ddf/ql?${DDFQL_QUERY_IN_URLON}`

------

#### **POST** `/api/ddf/ql`

As a body for this post request - DDFQL should be sent with `Content-Type` set as `application/json`

Response is the same as in `/api/ddf/ql?${DDFQL_QUERY_IN_URLON}`

### [Waffle Server Import CLI](https://github.com/Gapminder/waffle-server-import-cli)

#### **POST** `/api/ddf/cli/authenticate`

This route is used for user authentication in WS and generates expirable authentication token (token's time to live is 1 hour).

In the request body following parameters should be present:
  - **email**
  - **password**

In the case of a successful request, following response will be sent:

```json
{
  "success": true,
  "data": {
    "token": "${TOKEN_VALUE}"
  }
}
```

In the case of an unsuccessful request, following response will be sent:

```json
{
  "success": false,
  "error": "${ERROR_MESSAGE}"
}
```

-------
#### **GET** `/api/ddf/cli/prestored-queries?waffle-server-token=${AUTH_TOKEN}`

`${AUTH_TOKEN}` is a token acquired from  `/api/ddf/cli/authenticate`

This route is used for getting all available datasets for the current user with their versions.

In the case of a successful request, following response will be sent:

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "${TIME_OF_DATASET_CREATION}",
      "datasetName": "${NAME_OF_THE_DATASET}",
      "githubUrl": "${URL_TO_DATASET_REPO_ON_GITHUB_IN_SSH_FORMAT}",
      "version": "${COMMIT_WHICH_CAN_BE_QUERIED_ON_WS_FOR_THIS_DATASET}",
      "isDefault": "${IS_THIS_DATASET_DEFAULT}"
    },
    "..."
  ]
}
```

In the case of an unsuccessful request following response will be sent:

```json
{
  "success": false,
  "error": "${ERROR_MESSAGE}"
}
```

-------

#### **GET** `/api/ddf/cli/git-commits-list?waffle-server-token=${AUTH_TOKEN}`

`${AUTH_TOKEN}` is a token that is acquired from  `/api/ddf/cli/authenticate`

In the request query following parameters should be present:
  - **github** - GitHub URL in ssh format

This route gets available commits for repo URL (repo URL should be in the ssh format).

In the case of a successful request, following response will be sent:

```json
{
  "success": true,
  "data": {
    "commits": [ "${commits available for given github url on WS}" ]
  }
}
```

In the case of an  unsuccessful request, following response will be sent:

```json
{
  "success": false,
  "error": "${ERROR_MESSAGE}"
}
```

-----

#### **GET** `/api/ddf/cli/commit-of-latest-dataset-version?waffle-server-token=${AUTH_TOKEN}`

`${AUTH_TOKEN}` is a token that acquired from  `/api/ddf/cli/authenticate`

Serves metadata regarding latest dataset version

Following parameters should be provided within the query
  - **github** - GitHub URL in ssh format;

In the case of a successful request, following response will be sent:

```json
{
  "success": true,
  "data": {
    "github": "${DATASET_REPO_GITHUB_URL_IN_SSH_FORMAT}",
    "dataset": "${NAME_OF_THE_DATASET}",
    "commit": "${COMMIT_HASH}"
  }
}
```

In the case of an unsuccessful request following response will be sent:

```json
{
  "success": false,
  "error": "${ERROR_MESSAGE}"
}
```

-----

#### **GET** `/api/ddf/cli/transactions/latest/status?waffle-server-token=${AUTH_TOKEN}`

`${AUTH_TOKEN}` is a token that is acquired from  `/api/ddf/cli/authenticate`

Gives information about latest transaction performed for the given dataset.

Following parameters should be provided within the query
  - **datasetName** - name of the dataset like `open-numbers/ddf--gapminder--systema_globalis`

In the case of the successful request following response will be sent:

  ```json
  {
    "success": true,
    "data": {
        "datasetName": "${NAME_OF_THE_DATASET}",
        "transaction": {
          "lastError": "${LATEST_OCCURRED_ERROR_IN_SCOPE_OF_TRANSACTION}",
          "commit": "${COMMIT_THAT_WAS_APPLIED}",
          "status": "${STATUS_OF_TRANSACTION}",
          "createdAt": "${TIME_OF_TRANSACTION_CREATION}"
        },
        "modifiedObjects": {
            "concepts": "${AMOUNT_OF_TOUCHED_IN_TRANSACTION_CONCEPTS}",
            "entities": "${AMOUNT_OF_TOUCHED_IN_TRANSACTION_ENTITIES}",
            "datapoints": "${AMOUNT_OF_TOUCHED_IN_TRANSACTION_DATAPOINTS}"
        }
    }
  }
  ```
  `${STATUS_OF_TRANSACTION}` might have either __Completed__ or __In progress__ value

  In the case of the unsuccessful request following response will be sent:

  ```json
  {
    "success": false,
    "error": "${ERROR_MESSAGE}"
  }
  ```

------

#### **GET** `/api/ddf/cli/datasets/private?waffle-server-token=${AUTH_TOKEN}`

`${AUTH_TOKEN}` is a token that is acquired from  `/api/ddf/cli/authenticate`

Fetches all available private datasets (only successfully imported)

In the case of the successful request following response will be sent:

```json
{
  "success": true,
  "data": [
    {
      "name": "${NAME_OF_THE_PRIVATE_DATASET}",
      "githubUrl": "${URL_TO_DATASET_GITHUB_REPO}"
    },
    "..."
  ]
}
```

In the case of the unsuccessful request following response will be sent:

```json
{
  "success": false,
  "error": "${ERROR_MESSAGE}"
}
```

------

#### **GET** `/api/ddf/cli/datasets/removable?waffle-server-token=${AUTH_TOKEN}`

`${AUTH_TOKEN}` is a token that is acquired from  `/api/ddf/cli/authenticate`

Fetches all datasets available for removal (only successfully imported and not default)

In the case of the successful request following response will be sent:

```json
{
  "success": true,
  "data": [
    {
      "name": "${NAME_OF_THE_PRIVATE_DATASET}",
      "githubUrl": "${URL_TO_DATASET_GITHUB_REPO}"
    },
    "..."
  ]
}
```

In the case of the unsuccessful request following response will be sent:

```json
{
  "success": false,
  "error": "${ERROR_MESSAGE}"
}
```

------

#### **GET** `/api/ddf/cli/datasets/inProgress?waffle-server-token=${AUTH_TOKEN}`

`${AUTH_TOKEN}` is a token that is acquired from  `/api/ddf/cli/authenticate`

Fetches all datasets that are currently being imported, updated or removed

In the case of the successful request following response will be sent:

```json
{
  "success": true,
  "data": [
    {
      "name": "${NAME_OF_THE_PRIVATE_DATASET}",
      "githubUrl": "${URL_TO_DATASET_GITHUB_REPO}"
    },
    "..."
  ]
}
```

In the case of the unsuccessful request following response will be sent:

```json
{
  "success": false,
  "error": "${ERROR_MESSAGE}"
}
```
------

####  **GET** `/api/ddf/cli/datasets/removalStatus?waffle-server-token=${AUTH_TOKEN}`

`${AUTH_TOKEN}` is a token that is acquired from  `/api/ddf/cli/authenticate`

Returns a stats object that contains information on how many concepts, entities, and datapoints were already removed from a requested dataset that is being removed.

Following parameters should be provided in the query
  - **datasetName** - name of the dataset like `open-numbers/ddf--gapminder--systema_globalis`

In the case of the successful request following response will be sent:

```json
{
  "success": true,
  "data": {
      "concepts": "${AMOUNT_OF_CONCEPTS_REMOVED_SO_FAR}",
      "entities": "${AMOUNT_OF_ENTITIES_REMOVED_SO_FAR}",
      "datapoints": "${AMOUNT_OF_DATAPOINTS_REMOVED_SO_FAR}",
    }
}
```

In the case of the unsuccessful request following response will be sent:

```json
{
  "success": false,
  "error": "${ERROR_MESSAGE}"
}
```

------

#### **POST** `/api/ddf/cli/update-incremental?waffle-server-token=${AUTH_TOKEN}`

`${AUTH_TOKEN}` is a token that is acquired from  `/api/ddf/cli/authenticate`

Starts dataset incremental update operation.

Following parameters should be provided in the request body:
  - **hashFrom** - from which hash commit update should be started;
  - **hashTo** - to which hash commit dataset should be updated;
  - **github** - url to dataset GitHub repo in the ssh format;

In the case of the successful request, only 'status code 200' will be sent - cause this operation is non-blocking and happens in the background

In the case of the unsuccessful request following response will be sent:

```json
{
  "success": false,
  "error": "${ERROR_MESSAGE}"
}
```

------

#### **POST** `/api/ddf/cli/import-dataset?waffle-server-token=${AUTH_TOKEN}`

`${AUTH_TOKEN}` is a token that is acquired from  `/api/ddf/cli/authenticate`

Starts dataset importing operation.

Following parameters should be provided in the request body:
  - **commit** - from which hash commit importing should be started
  - **github** - url to dataset github repo in the ssh format
  - **repoType** (optional, "public" by default) - url to dataset github repo in the ssh format

In the case of the successful request, only 'status code 200' will be sent - cause this operation is non-blocking and happens in the background.

In the case of the unsuccessful request following response will be sent:

```json
{
  "success": false,
  "error": "${ERROR_MESSAGE}"
}
```

------

#### **POST** `/api/ddf/cli/remove-dataset?waffle-server-token=${AUTH_TOKEN}`

`${AUTH_TOKEN}` is a token that is acquired from  `/api/ddf/cli/authenticate`

Starts dataset removing operation.

Following parameters should be provided in the request body:
  - **datasetName** - name of the imported dataset in a format like `open-numbers/ddf--gapminder--systema_globalis`

In the case of the successful request, only 'status code 200' will be sent - cause this operation is non-blocking and happens in the background.

In the case of the unsuccessful request following response will be sent:

```json
{
  "success": false,
  "error": "${ERROR_MESSAGE}"
}
```

------

#### **POST** `/api/ddf/cli/transactions/latest/rollback?waffle-server-token=${AUTH_TOKEN}`

`${AUTH_TOKEN}` is a token that is acquired from  `/api/ddf/cli/authenticate`

Starts dataset rollback operation, which removes all the changes that were done by the latest failed transaction.

Following parameters should be provided in the request body:
  - **datasetName** - name of the imported dataset in a format like `open-numbers/ddf--gapminder--systema_globalis`

In the case of the successful request following response will be sent:

```json
{
  "success": true,
  "message": "${INFORMATION_MESSAGE_ABOUT_OPERATION_STATE}"
}
```

In the case of an unsuccessful request following response will be sent:

```json
{
  "success": false,
  "error": "${ERROR_MESSAGE}"
}
```

------

#### **POST** `/api/ddf/cli/datasets/default?waffle-server-token=${AUTH_TOKEN}`

`${AUTH_TOKEN}` is a token that is acquired from  `/api/ddf/cli/authenticate`

Sets the default dataset, which will be used by default to serve data in response to DDFQL queries.
If no default dataset is set and there is no dataset in DDFQL query - then an error is generated.
Every change of the default dataset causes cache invalidation on WS.
There should be only one default dataset.

Following parameters should be provided in the request body:
  - **datasetName** - name of the imported dataset in the following format `open-numbers/ddf--gapminder--systema_globalis`;
  - **commit** - version of dataset that should be considered default;

In the case of the successful request following response will be sent:

```json
{
  "success": true,
  "data": {
    "name": "${DEFAULT_DATASET_NAME}",
    "commit": "${DEFAULT_DATASET_VERSION}",
    "createdAt": "${VERSION_APPLYING_TIME}"
  }
}
```

In the case of an unsuccessful request following response will be sent:

```json
{
  "success": false,
  "error": "${ERROR_MESSAGE}"
}
```

------

#### **POST** `/api/ddf/cli/datasets/accessToken?waffle-server-token=${AUTH_TOKEN}`

`${AUTH_TOKEN}` is a token that is acquired from  `/api/ddf/cli/authenticate`

Generates access token for a private dataset. In case, if there are a  couple of subsequent generations on the same dataset, the previous token will be overwritten.
Only with this token user will be able to access private datasets.

Following parameters should be provided in the request body:
  - **datasetName** - name of the imported dataset in a format like `open-numbers/ddf--gapminder--systema_globalis`

In the case of the successful request following response will be sent:

```json
{
  "success": true,
  "data": {
    "accessToken": "${DATASET_ACCESS_TOKEN}"
  }
}
```

In the case of an unsuccessful request following response will be sent:

```json
{
  "success": false,
  "error": "${ERROR_MESSAGE}"
}
```

------

#### **POST** `/api/ddf/cli/cache/clean?waffle-server-token=${AUTH_TOKEN}`

`${AUTH_TOKEN}` is a token that is acquired from  `/api/ddf/cli/authenticate`

Cleans cache on WS. The cache will be cleaned globally (for all datasets available).

In the case of the successful request following response will be sent:

```json
{
  "success": true,
  "message": "${INFORMATION_MESSAGE_ABOUT_OPERATION_STATE}"
}
```

In the case of an unsuccessful request following response will be sent:

```json
{
  "success": false,
  "error": "${ERROR_MESSAGE}"
}
```

### [Gapminder Vizabi](https://github.com/vizabi/vizabi)

#### **GET** `/api/vizabi/mc_precomputed_shapes.json`

The following response will be sent:

```json
{
  "1800": {...},
  "1801": {...},
  ...
  "2029": {...},
  "2030": {...}
}
```

#### **GET** `/api/vizabi/world-50m.json`

The following response will be sent:

```json
{
  "type": "Topology",
  "objects": {...},
  "arcs": {...},
  "transform": {...}
}
```

### Development Waffle Server API

#### **POST** `/api/development/populate-documents`

Following parameters should be provided in the request body:
  - **datasetName** - Name from which data should be fetched
  - **commit** - version of given dataset
  - **collection** - to which collection query should be sent
  - **query** - query from which response should be populated. By 'populated' I mean substitute links to other collection with actual objects from them. Only ONE level deep.

In the case of the successful request following response will be sent:

```json
{
  "success": true,
  "data": [ "Array of populated raw mongo documents" ]
}
```

In the case of an unsuccessful request following response will be sent:

```json
{
  "success": false,
  "error": "${ERROR_MESSAGE}"
}
```
