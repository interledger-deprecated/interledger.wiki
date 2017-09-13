
[MAINTENANCE] this tutorial is currently not working, we hope to have it correct again later today (13 sep 2017)

**[MAINTENANCE] this tutorial is currently not working, we hope to have it correct again later today (13 sep 2017)**

[MAINTENANCE] this tutorial is currently not working, we hope to have it correct again later today (13 sep 2017)


# Second step: Connect an XRP testnet wallet
* Get XRP credentials for three accounts, from https://ripple.com/build/ripple-test-net/
* Edit `config/server.js`, `config/client1.js` and `config/client2.js` in your local checkout of ilp-node (which is `./node_modules/ilp-node/` if you followed [the Hello Interledger tutorial](https://github.com/interledger/interledger/wiki/IToT-1-Hello-Interledger)).
* Make sure the 'xrp.connector' of client1 is equal to the 'xrp.address' of the server.
* Use the flood script to send XRP to CLP, CLP to XRP, and XRP to XRP payments, in one screen:
```sh
$ node src/server-from-config-file.js
started { clp:
   { listen: 8000,
     path: '/ilp-node-3/api/v1',
     name: 'ab833ece33938b2327b0d7ab78a28a39c498c9915e8ab05026d5400f0fa2da34',
     initialBalancePerPeer: 10000,
     upstreams: [] },
  xrp:
   { secret: 'shvKKDpRGMyKMUVn4EyMqCh9BQoP9',
     address: 'rhjRdyVNcaTNLXp3rkK4KtjCdUd9YEgrPs',
     server: 'wss://s.altnet.rippletest.net:51233',
     prefix: 'test.crypto.xrp.' } }
```
and in another screen:
```sh
$ node scripts/flood.js 10 clp xrp
[ '/Users/michiel/.nvm/versions/node/v7.7.1/bin/node',
  '/Users/michiel/gh/michielbdejong/ilp-node/scripts/flood.js',
  '10',
  'clp',
  'xrp' ]
flooder open, flooding
10 transfers took 36368ms, that is 0.27496700395952484 payments per second.
$ node scripts/flood.js 10 xrp clp
[ '/Users/michiel/.nvm/versions/node/v7.7.1/bin/node',
  '/Users/michiel/gh/michielbdejong/ilp-node/scripts/flood.js',
  '10',
  'xrp',
  'clp' ]
flooder open, flooding
10 transfers took 34674ms, that is 0.2884005306569764 payments per second.
^C
$ node scripts/flood.js 1 xrp xrp
[ '/Users/michiel/.nvm/versions/node/v7.7.1/bin/node',
  '/Users/michiel/gh/michielbdejong/ilp-node/scripts/flood.js',
  '1',
  'xrp',
  'xrp' ]
flooder open, flooding
could not forward, rejecting
could not forward, rejecting
could not forward, rejecting
could not forward, rejecting
could not forward, rejecting
could not forward, rejecting
could not forward, rejecting
could not forward, rejecting
could not forward, rejecting
could not forward, rejecting
^C
```
* You should see it can do around 0.3 payments per second if one or both of the hops go over the XRP testnet
* As you can see, xrp -> xrp is currently broken, see https://github.com/michielbdejong/ilp-node/issues/31#issuecomment-328510377

# What just happened?

TODO: describe vouching and link to https://github.com/interledger/interledger/wiki/Interledger-over-XRP

# Rollback

TODO: show how CLP balance decreases whenever your on-ledger transfer is rejected.

# Next

Although you now made a payment over the XRP testnet ledger, it was still a payment from yourself to yourself. It would be more interesting to connect the Interledger testnet of testnets, and interact with other users there. In the next tutorial, you'll connect to the Amundsen IToT bootstrap node, and learn how to set up an IToT node yourself.