At the step of generating configs, you created three configuration files for your Observer:

* `migrate.yaml` with database parameters for a PostgreSQL instance that you're using to store data from Insolar Platform.
* `observer.yaml` with parameters for your Observer node.
* `observerapi.yaml` with parameters for your Observer node API.

## Database parameters

db:
  url: postgres://postgres@localhost/postgres?sslmode=disable
  poolsize: 100
  attempts: 5
  attemptinterval: 3s


## Observer parameters

log:
  level: debug
  format: text
  outputtype: stderr
  outputparams: ""
  buffer: 0
db:
  url: postgres://postgres@localhost/postgres?sslmode=disable
  poolsize: 100
  attempts: 5
  attemptinterval: 3s
replicator:
  addr: 127.0.0.1:5678
  maxtransportmsg: 1073741824
  attempts: 2147483647
  attemptinterval: 10s
  fastforwardinterval: 250ms
  batchsize: 2000
  cachesize: 10000
  auth:
    required: true
    url: https://{access_token_url}
    login: '{unique_login}'
    password: '{strong_password}'
    refreshoffset: 60
    timeout: 15s
    insecuretls: false
  listen: :8888


## Observer API parameters

listen: :0
db:
  url: postgres://postgres@localhost/postgres?sslmode=disable
  poolsize: 0
  attempts: 5
  attemptinterval: 3s
log:
  level: debug
  format: text
  outputtype: stderr
  outputparams: ""
  buffer: 0
