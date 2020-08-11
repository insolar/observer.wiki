Below you can find some possible error cases and solutions for them.

**Case #1**

Problem: The Node cannot reach Insolar MainNet and user sees `desc = "transport: Error while dialing dial tcp 137.117.138.205:5678: connect: network is unreachable` in the logs.

Possible cause: Internet connection is down.

Solution: Wait till your connection is restored or actively restore your connection if possible. The Node keeps reconnecting and logging its reconnecting attempts till the connection is up.

_______________

**Case #2**

Problem: The Node cannot reach Insolar MainNet and user sees `desc = "transport: Error while dialing dial tcp: lookup XXX.XXX.XXX.XXX: no such host"` in the logs.

Possible cause: Incorrect address of the Insolar authentication service or Insolar MainNet in the `<path_to_your_observer_node>/.artifacts/observer.yaml` configuration file.

Solution: Use the default value for the `addr` and `url` parameters in `observer.yaml`. If the problem persists, check that your Internet connection is active. If everything is fine with the connection, [contact Insolar Team](mailto:support@insolar.io) to learn if the address of the Insolar authentication service or Insolar MainNet has changed.

_______________


**Case #3**

Problem: The Node cannot reach Insolar MainNet and user sees `desc = "transport: Error while dialing dial tcp XXX.XXX.XXX.XXX:YYYY: connect: connection refused timeout"` in the logs.

Possible cause: Insolar MainNet may be inaccessible due to an urgent unexpected maintenance.

Solution: Let the Node keep reconnecting and when the maintenance is done the Node will auto-resume downloading data from the MainNet.

_______________

**Case #4**

Problem: The Node isn't downloading the data and user sees `rpc error: code = Unauthenticated desc = transport: can't get access_token` in the logs.

Possible causes: 

1. No valid access to the Heavy Material Node
2. Incorrectly set credentials in `observerl.yaml`
3. Unrecognized activity from the user

Solution:
 
1. [Check if you've obtained an authorized access to Insolar MainNet](https://github.com/insolar/observer/blob/master/README.md#obtain-access). 
2. If yes, then check that you've set login and password correctly in `<path_to_your_observer_node>/.artifacts/observer.yaml`:
```
replicator:
   auth:
      login: ""
      password: ""
```
3. If your login and password are set correctly correctly, the case may be that there has been unrecognized activity from your account and it has been temporarily suspended. In this case, please contact Insolar Team on Telegram or [via email](mailto:support@insolar.io).

_______________

**Case #5**

Problem: User sees `panic: failed to insert record to storage: can't insert batch of requests: ERROR #XXXXX could not extend file "XXXXXX": No space left on device` in the logs.

Possible cause: Not enough SSD space allocated for the PostgreSQL database where the Node writes the data.

Solution: Allocate more space and restart your Node instance.

_______________

**Case #6**

Problem: User sees `version of the observer is outdated. Please upgrade this client`. Observer node cannot get fresh data flow from the trusted Heavy Material Node.

Possible cause: Insolar MainNet has undergone an update. User's Observer node instance needs to be updated to match the current MainNet version. 

Solution: Update Observer node instance as described in the [Observer node readme]https://github.com/insolar/observer/blob/master/README.md#future-node-updates).