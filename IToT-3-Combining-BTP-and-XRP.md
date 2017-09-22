# Vouch for an XRP testnet wallet
* Get XRP credentials for three accounts, from https://ripple.com/build/ripple-test-net/, like you did in [the first tutorial](IToT-1-Interledger-over-XRP.md).
* Edit `config/server.js`, `config/client1.js` and `config/client2.js` in your local checkout of ilp-node (which is `./node_modules/ilp-node/` if you followed [the Interledger-over-BTP tutorial](https://github.com/interledger/interledger/wiki/IToT-2-Interledger-over-BTP)).
* Use the flood script to send XRP to BTP, BTP to XRP, and XRP to XRP payments, in one screen:
```sh
$ npm install michielbdejong/ilp-node#62a7979
$ node ./node_modules/ilp-node/src/server-from-config-file.js
started { btp:
   { listen: 8000,
     path: '/ilp-node-4/api/v1',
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
$ node ./node_modules/ilp-node/scripts/flood.js 10 btp xrp
[ '/Users/michiel/.nvm/versions/node/v7.7.1/bin/node',
  '/Users/michiel/gh/michielbdejong/ilp-node/scripts/flood.js',
  '10',
  'btp',
  'xrp' ]
flooder open, flooding
10 transfers took 36368ms, that is 0.27496700395952484 payments per second.
$ node scripts/flood.js 10 xrp btp
[ '/Users/michiel/.nvm/versions/node/v7.7.1/bin/node',
  '/Users/michiel/gh/michielbdejong/ilp-node/scripts/flood.js',
  '10',
  'xrp',
  'btp' ]
flooder open, flooding
10 transfers took 34674ms, that is 0.2884005306569764 payments per second.
^C
$ node scripts/flood.js 10 xrp xrp
[ '/Users/michiel/.nvm/versions/node/v7.7.1/bin/node',
  '/Users/michiel/gh/michielbdejong/ilp-node/scripts/flood.js',
  '10',
  'xrp',
  'xrp' ]
flooder open, flooding
10 transfers took 39172ms, that is 0.2552843868069029 payments per second.
^C
```
* You should see it can do around 0.3 payments per second if one or both of the hops go over the XRP testnet
* As you can see, it's necessary to hit Ctrl-C after the test completes; alternatively, you can wait for 20 second. This is due to https://github.com/ripple/ripple-lib/issues/792

# What just happened?

TODO: describe vouching and link to https://github.com/interledger/interledger/wiki/Interledger-over-XRP

# Rollback

TODO: show how BTP balance decreases whenever your on-ledger transfer is rejected.

# Next

Although you now made a payment over the XRP testnet ledger, it was still a payment from yourself to yourself. It would be more interesting to connect the Interledger testnet of testnets, and interact with other users there. In the next tutorial, you'll connect to the Amundsen IToT bootstrap node, and learn how to set up an IToT node yourself.
