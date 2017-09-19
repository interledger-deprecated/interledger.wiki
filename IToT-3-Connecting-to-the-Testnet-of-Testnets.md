[MAINTENANCE: Amundsen and the Interfaucet are currently being upgraded, come to https://gitter.im/interledger/testnet-of-testnets for updates!]
[MAINTENANCE: Amundsen and the Interfaucet are currently being upgraded, come to https://gitter.im/interledger/testnet-of-testnets for updates!]
[MAINTENANCE: Amundsen and the Interfaucet are currently being upgraded, come to https://gitter.im/interledger/testnet-of-testnets for updates!]

# Connect to the Amundsen bootstrap node

* Go into a clean directory and run `npm install ilp-node@3.4.0`
* Run `node ./node_modules/ilp-node/scripts/genSecrets.js wss://amundsen.michielbdejong.com/ilp-node-3/api/v1` to switch your `config/client1.js` and  `config/client2.js` files from two local BTP accounts to two BTP accounts at the hosted 'Amundsen' testnet connector.

# Using the interfaucet

Just like each individual crypto-currency testnet usually has a faucet that gives out free money, the Interledger Testnet of Testnets has an "Interfaucet". You can send it an [Interledger Payment Request](https://interledger.org/rfcs/0011-interledger-payment-request/draft-1.html) by doing a HTTP GET to https://interfaucet.herokuapp.com/fund/<IPR.toString('hex')>. To do this easily and programmatically, while at the same time running your ILP node as a client of Amundsen, you can run `node ./node_modules/ilp-node/scripts/fund` and leave that script running while in your browser you open the URL it gives you.

# Run a node on the IToT yourself

If you have a server with a DNS domain name pointing to it, you can configure your node to listen for https requests on port 443 by removing `listen: 8000` from your server config, and setting `tls: 'my.domain.com'` instead.
