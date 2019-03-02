* **getnodebenchmarks**

Command to test node benchmarks

* **getzelnodestatus**

Print zelnode status

* **startzelnode "local|all|missing|disabled|alias" lockwallet ( "alias" )**

Attempts to start one or more zelnode(s)

commonly used as:

**startzelnode local false** 

_Attempts to start one or more zelnode(s) on zelnode_

**startzelnode alias false [ZelnodeName]**

_Attempts to start one or more zelnode(s) on control wallet_

* **createzelnodekey**

Create a new zelnode private key

* **getzelnodecount**

Get zelnode count values

* **listzelnodes**
listzelnodes ( "filter" )

Get a ranked list of zelnodes

Arguments:
1. "filter"    (string, optional) Filter search text. Partial match by txhash, status, or addr.

