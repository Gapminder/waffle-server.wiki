You could flexible change the logging level and transports when necessary.

**Example**
`NODE_ENV=development LOG_LEVEL=error LOG_TRANSPORTS=console,file node ./server.js`

**Default values**

- _local:_
  * log level: info
  * log transport: console, file

- _development:_
  * log level: info
  * log transport: console

- _stage:_
  * log level: warn
  * log transport: file

- _production:_
  * log level: error
  * log transport: file