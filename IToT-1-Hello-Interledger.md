# Before you start:
* connect to https://gitter.im/interledger/testnet-of-testnets . We're here to help, and the testnet of testnets is still a work in progress, so you'll probably need our help soon.
* we love hearing from people like you, so even if you don't need help, just come and say Hi! :)

# First step: Set up an ILP node on your laptop
* make sure you have node installed (you can easily install it using http://nvm.sh)
* In one screen:
```sh
$ npm install ilp-node@3.0.2
$ node ./node_modules/ilp-node/src/server-from-config-file
le.challenges[tls-sni-01].loopback should be defined as function (opts, domain, token, cb) { ... } and should prove (by external means) that the ACME server challenge 'tls-sni-01' will succeed
[le/lib/middleware.js] created middleware
connect is unlocking: await this.web3.personal.unlockAccount( 0xFA5B9836C46B6559BE750B2F3C12657081FAB858 xidaequeequuu4xah8Ohnoo1Aesumiech6tiay1h
(node:7236) UnhandledPromiseRejectionWarning: Unhandled promise rejection (rejection id: 2): Error: Invalid JSON RPC response: undefined
(node:7236) DeprecationWarning: Unhandled promise rejections are deprecated. In the future, promise rejections that are not handled will terminate the Node.js process with a non-zero exit code.
```

In another:
```js
$ node ./node_modules/ilp-node/scripts/flood.js 10000 clp clp
[ '/Users/michiel/.nvm/versions/node/v7.7.1/bin/node',
  '/Users/michiel/gh/michielbdejong/ilp-node/scripts/flood.js',
  '10000',
  'clp',
  'clp' ]
10000 transfers took 3058ms, that is 3270.1111837802487 payments per second.
```

* You should see it can do around 3000 payments per second.

FIXME: https://github.com/michielbdejong/ilp-node/issues/30

# What just happened?

* The command in the first screen starts an Interledger connector. It listens for insecure WebSockets on `ws://localhost:8000`.
* The command in the second screen creates an Interledger sender and an Interledger receiver. Both connect to the connector, as WebSocket clients.
* Then, the receiver queries the connector to find out its Interledger address.
* The receiver passes its address to the sender, who then sends 10,000 'PREPARE' messages to the connector.
* The connector recognized the destination address as the receiver's, and forwards the payments by creating another 10,000 prepared transfers.
* The receiver fulfills its incoming transfers using the fulfillments which it shares with the sender in the script in the second screen.
* The connector relays these fulfillments back to the sender.

# Interledger chaining

What's interesting is to compare one of the connector-to-receiver ("outgoing") transfers to the sender-to-connector ("incoming") transfer which it corresponds to; together, the two _ledger transfers_ form one _interledger payment_:
* it will have the same executionCondition (so that a fulfillment for the outgoing transfer will always be useful as the fulfillment of, also, the incoming transfer)
* it will have an amount that is worth at most as much as the incoming transfer's amount (otherwise the connector loses money in the deal)
* its timeout will be a little bit before the incoming transfer's timeout (so that the connector still has time to fulfill the incoming transfer if the outgoing transfer is fulfilled just-in-time)

# Next

This little example showed an Interledger payment that stays within your laptop. In the next tutorial, we'll make one that goes over the XRP ledger.