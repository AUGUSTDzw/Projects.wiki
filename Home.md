- [Threads API](#)
  * [All Threads](#Threads)
    + [api](#GET-API)
    + [DDL](#DDL1)
  * [Threads for certain user](#Threads-for-certain-user)
    + [api](#GET-API2)
    + [DDL](#DDL2)
  * [Messages](#Messages)
    + [api](#GET-API3)
    + [DDL](#DDL3)


# Threads

 ## GET API - All Threads
 /sap/opu/odata/sap/ZGW_MESSAGE_CR51_SRV/ZDDL_ALL_THREADS

 ## DDL1
| DDL | ZDDL_ALL_THREADS|
|--|--|
| SQL VIEW| ZVALLTHRDS|



# Threads for certain user

 ## GET API2
 /sap/opu/odata/sap/ZGW_MESSAGE_CR51_SRV/ZDDL_ALL_THREADS

 ## DDL2
| DDL | ZDDL_THREADS|
|--|--|
| SQL VIEW| ZVTHREADS|

# Messages

 ## GET API3
 /sap/opu/odata/sap/ZGW_MESSAGE_CR51_SRV/ZDDL_THREADS(Messagethread=guid'000d3ab3-1804-1eeb-8ef6-25eb1ad8c84f',MessageID=guid'000d3ab3-1804-1eeb-8ef6-277801f6c84f',ReceiverID=guid'000d3ab3-1804-1eeb-8ef6-277801f6e84f')/to_Messages

## DDL3
| DDL | ZDDL_MESSAGES|
|--|--|
| SQL VIEW| ZVMSG|


