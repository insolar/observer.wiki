At the step of generating configs, you've created three configuration files at `./.artifacts/` for your Observer node:

* `migrate.yaml` with database parameters for a PostgreSQL instance you're using to store data obtained from Insolar Platform.
* `observer.yaml` with parameters for your Observer node that collects data from Insolar Platform.
* `observerapi.yaml` with parameters for your Observer node API that gives you access to the stored data.

## `migrate.yaml`

Database parameters for table initiation in PostgreSQL. 

### `db` section

| Parameter       | Data type | Default value                                          | Recommended value | Description                                                                                                                                       |
|-----------------|-----------|--------------------------------------------------------|-------------|---------------------------------------------------------------------------------------------------------------------------------------------------|
| url             | string    | postgres://postgres@localhost/postgres?sslmode=disable |             | Connection to your chosen PostgreSQL instance. Format: db_type://user@host/db?sslmode=mode                                                        |
| poolsize        | int       | 100                                                    |             | Maximum number of connections to the database.                                                                                                    |
| attempts        | int       | 5                                                      |             | Maximum number of attempts to connect to the database.                                                                                            |
| attemptinterval | string    | 3s                                                     |             | Interval between connection attempts. Go syntax requires explicit declaration of time units, otherwise any int value is recognized as nanosecond. |

## `observer.yaml`

Observer node parameters.

### `log` section
Logging paramaters.
| Parameter    | Data type | Default value | Recommended | Description                                                                                                      |
|--------------|-----------|---------------|-------------|------------------------------------------------------------------------------------------------------------------|
| level        | enum      | debug         |             | Logging level. Available values: `debug`, `info`, `error`, `warning`, `fatal`, `panic`.                          |
| format       | enum      | text          |             | Log output format. Available values: `json`, `text`.                                                             |
| outputtype   | enum      | stderr        |             | Log output type. Available values: `stderr`, `syslog`.                                                           |
| outputparams | string    | ""            |             | Arbitrary output parameters that depend on `outputtype`. Available values: n/a.                                  |
| buffer       | int       | 0             |             | Number of regular log events to be buffered. Used only in debugging during the development process. `0`—disable. |

### `db` section

| Parameter       | Data type | Default value                                          | Recommended value | Description                                                                                                                                       |
|-----------------|-----------|--------------------------------------------------------|-------------|---------------------------------------------------------------------------------------------------------------------------------------------------|
| url             | string    | postgres://postgres@localhost/postgres?sslmode=disable |             | Connection to your chosen PostgreSQL instance. Format: db_type://user@host/db?sslmode=mode                                                        |
| poolsize        | int       | 100                                                    |             | Maximum number of connections to the database.                                                                                                    |
| attempts        | int       | 5                                                      |             | Maximum number of attempts to connect to the database.                                                                                            |
| attemptinterval | string    | 3s                                                     |             | Interval between connection attempts. Go syntax requires explicit declaration of time units, otherwise any int value is recognized as nanosecond. |

### replicator — Observer node parameters
  addr: 127.0.0.1:5678 — address of the trusted Heavy Material Node on Insolar MainNet (string)
  maxtransportmsg: 1073741824 - maximum message size for Observer to send to and receive from the HMN (int)
  attempts: 2147483647 - max number of request attempts to the HMN from Observer (int)
  attemptinterval: 10s — interval between request attempts in the regular mode == after full sync with the HMN, usually equal to one pulse (string)
  fastforwardinterval: 250ms - interval between requests in the fast forward mode while catching up with the latest state of  the HMN  (string)
  batchsize: 2000 — max size of a record batch for the HMN to stream to Observer. Used to balance the RAM load on Observer (uint32)
  cachesize: 10000 — hot cache for the latest records received from the HME for faster data operation (int)
  auth — authentication parameters
    required: true — binding with the authentication service (mandatory for the current Observer implementation; requires `true` for correct Observer behavior; boolean)
    url: https://{access_token_url} — authentication service address to obtain an authentication token from (string)
    login: '{unique_login}' — login for your Observer node (string)
    password: '{strong_password}' — password for your Observer node (string)
    refreshoffset: 60 — timespan till the expiration moment within which to obtain a new token (int)
    timeout: 15s — time to wait for an answer from the authentication service (string)
    insecuretls: false — indicator of a secure connection to the authentication service and HMN (true — HTTP connection, false — secure connection)
  listen: :8888 — local address to obtain metrics data in the Prometheus format


## Observer API parameters

listen: :0 — address of Observer API
db - database parameters 
  url: postgres://postgres@localhost/postgres?sslmode=disable - connection to your chosen PostgreSQL instance
  poolsize: 100 - fixed maximum number of connections to the database (int)
  attempts: 5 - max number of attempts to reconnect to the database (int)
  attemptinterval: 3s - interval between connection attempts (Go syntax requires explicit declaration of time units: s for seconds, otherwise the value is recognized as nanoseconds; string)
log — logging parameters 
  level: debug — logging level (debug, info)
  format: text — log output format (json, text)
  outputtype: stderr — lot output type (stderr, syslog)
  outputparams: "" — output parameters (depends on outputtype)
  buffer: 0 — number of regular log events to be buffered (0 - disable)
