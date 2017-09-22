WARNING: There are currently some troubles with the interfaucet, which will lead to you seeing a Heroku error page when trying to open the URL from the fund.js script. Somebody will update this wiki page once they are fixed!

# Connect to the Amundsen bootstrap node

* Go into a clean directory and run `npm install ilp-node@3.4.1`
* Run `node ./node_modules/ilp-node/scripts/genSecrets.js wss://amundsen.michielbdejong.com/ilp-node-3/api/v1` to switch your `./node_modules/ilp-node/config/client1.js` and  `./node_modules/ilp-node/config/client2.js` files from two local BTP accounts to two BTP accounts at the hosted 'Amundsen' testnet connector.

# Using the interfaucet

Just like each individual crypto-currency testnet usually has a faucet that gives out free money, the Interledger Testnet of Testnets has an "Interfaucet". You can send it an [Interledger Payment Request](https://interledger.org/rfcs/0011-interledger-payment-request/draft-1.html) by doing a HTTP GET to https://interfaucet.herokuapp.com/fund/<IPR.toString('hex')>. To do this easily and programmatically, while at the same time running your ILP node as a client of Amundsen, you can run `node ./node_modules/ilp-node/scripts/fund` and leave that script running while in your browser you open the URL it gives you. The output should look something like:
```sh
$ node node_modules/ilp-node/scripts/fund.js
knowFulfillment <Buffer e0 20 91 8a 43 a2 08 98 98 b8 89 83 d4 a3 2f 80 66 07 4f aa ee 42 b9 f9 8b 5a 8f c1 a0 07 f9 8d> <Buffer ae e2 5c 31 d9 6f 03 9c 18 05 65 4b 9f 89 eb da 6b 3d 5c 1a 57 35 5f 1c 81 e4 a9 4a 67 49 50 3e>
getting my ilp address
got my ilp address { protocolName: 'info',
  contentType: 0,
  data: <Buffer 02 82 00 99 70 65 65 72 2e 74 65 73 74 69 6e 67 2e 61 62 38 33 33 65 63 65 33 33 39 33 38 62 32 33 32 37 62 30 64 37 61 62 37 38 61 32 38 61 33 39 63 ... > }
{ type: 2,
  address: 'peer.testing.ab833ece33938b2327b0d7ab78a28a39c498c9915e8ab05026d5400f0fa2da34.downstream_88a3c467770cb0b86bf8c2cde6db5a495d731f4772f523b3b285225852fc9ee8' }
Please open https://interfaucet.herokuapp.com/fund/020181ad000000000000271081a1706565722e74657374696e672e616238333365636533333933386232333237623064376162373861323861333963343938633939313565386162303530323664353430306630666132646133342e646f776e73747265616d5f383861336334363737373063623062383662663863326364653664623561343935643733316634373732663532336233623238353232353835326663396565382e66756e642d6d650000e020918a43a2089898b88983d4a32f8066074faaee42b9f98b5a8fc1a007f98d
your balance 10000
your balance 10000
handleTransfer came in index! { amount: '10000',
  executionCondition: <Buffer e0 20 91 8a 43 a2 08 98 98 b8 89 83 d4 a3 2f 80 66 07 4f aa ee 42 b9 f9 8b 5a 8f c1 a0 07 f9 8d>,
  expiresAt: 2017-09-19T19:01:23.325Z } <Buffer 01 81 ad 00 00 00 00 00 00 27 10 81 a1 70 65 65 72 2e 74 65 73 74 69 6e 67 2e 61 62 38 33 33 65 63 65 33 33 39 33 38 62 32 33 32 37 62 30 64 37 61 62 ... >
know it!
your balance 20000
your balance 20000
your balance 20000
^C
```

Your browser window should show candy coming out of a faucet if your request succeeded, or an unhappy faucet if not. 

# Run a node on the IToT yourself

If you have a server with a DNS domain name pointing to it, you can configure your node to listen for https requests on port 443 by removing `listen: 8000` from your server config, and setting `tls: 'my.domain.com'` instead.
